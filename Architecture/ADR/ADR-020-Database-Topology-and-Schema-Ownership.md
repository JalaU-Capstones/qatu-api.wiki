---
title: ADR-020-Database-Topology-and-Schema-Ownership
---
# ADR-020: Database Topology and Schema Ownership

## Status
Accepted

## Date
2026-11-13

## Context

Qatu Marketplace uses Supabase for Authentication and Storage. Supabase owns two schemas:
- `auth` — `auth.users`, `auth.uid()`, `auth.jwt()`, `auth.role()`
- `storage` — `storage.objects`, `storage.foldername()`, `storage.buckets`

The application owns `public`. Domain tables live there: `profiles`, `roles`, `user_roles`, `categories`, `products`, `orders`, `order_items`, `payments`, `ratings`, `conversations`, `messages`, `notifications`, `cart_items`, `audit_logs`, `outbox_events`, `seller_applications`.

The current `api` repo blurs this boundary in four ways:

1. **Fake `auth` schema.** `20261010000001-enable-pgcrypto.js` conditionally creates `auth.users`, `auth.uid()`, and `create schema auth`. This shim is what makes Sequelize migrations runnable against `postgres:17-alpine` today, but it does not exist in production and creates a hidden coupling between the App DB and the Supabase-managed schema.
2. **Auth trigger in Sequelize migrations.** `20261010000019` and `20261010000029` create an `AFTER INSERT` trigger on `auth.users` from a tool (`sequelize-cli`) that does not own the schema.
3. **Auth seeds in Sequelize seeders.** `20261010000025` and `20261010000026` insert directly into `auth.users`.
4. **`supabase/seed.sql` missing.** `supabase/config.toml [db.seed] enabled = true` references the file, which is absent.

Additionally, `npx supabase db reset` runs `supabase/migrations/*.sql` **before** `sequelize-cli db:migrate`, so any cross-schema trigger that wants to write to `public.*` must be installed by Supabase migrations and must handle the case where `public.profiles` does not exist yet.

## Decision

We adopt **one Postgres database per environment** with **two schema owners**:

| Schema | Owner | Tools allowed to touch it |
|--------|-------|---------------------------|
| `auth.*` | Supabase | `supabase/migrations/*.sql`, `supabase/seed.sql` |
| `storage.*` | Supabase | `supabase/migrations/*.sql`, `supabase/seed.sql` |
| `public.*` | Sequelize (App) | `src/infrastructure/persistence/migrations/*.js`, `src/infrastructure/persistence/seeders/*.js` |

Cross-schema interaction is allowed only in the following two directions:

- **`public.*` → `auth.*`:** FK (`public.profiles.id → auth.users.id`) and RLS (`auth.uid()`, `auth.jwt()`, `auth.role()`) — these are read-only uses of the Supabase-managed functions and tables.
- **`auth.*` → `public.*`:** exactly one trigger — `handle_new_user` — installed by `supabase/migrations/*.sql` and guarded to no-op if `public.profiles` is absent.

Everything else is a violation. The `auth` shim is retired.

### Trigger defense pattern

`handle_new_user` must be defensive because it installs before `public.profiles`:

```sql
create or replace function public.handle_new_user()
returns trigger
language plpgsql
security definer
set search_path = public
as $$
begin
  if not exists (
    select 1 from information_schema.tables
    where table_schema = 'public' and table_name = 'profiles'
  ) then
    return new;
  end if;

  -- ... existing trigger logic (profile insert, role insert) ...

  return new;
end;
$$;

drop trigger if exists on_auth_user_created on auth.users;
create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_user();
```

This makes `npx supabase db reset` idempotent: the trigger is created, `supabase/seed.sql` inserts the seller and admin into `auth.users`, the trigger fires but is a no-op, and the rows exist without a profile — until `pnpm db:migrate` creates `public.profiles` and `pnpm db:seed:all` explicitly creates the profiles.

### Seeding model

| Data | Where | Tool |
|------|-------|------|
| `auth.users` rows (seller, admin) | `supabase/seed.sql` | `npx supabase db reset` |
| `public.profiles` + `public.user_roles` for those users | New Sequelize seeder (`YYYYMMDDHHMMSS-seed-profiles-for-seeded-users.js`) | `pnpm db:seed:all` |
| `public.roles`, `public.categories`, `public.products` | Existing Sequelize seeders, with `auth.users` insert removed | `pnpm db:seed:all` |

Passwords are never committed. `supabase/seed.sql` uses `crypt(:'seller_password', gen_salt('bf'))`. Local dev can use a documented default; CI and prod inject via env var.

### Default database URL

`.env.example` default moves from `postgresql://postgres:postgres@postgres:5432/postgres` (Modo B hybrid) to `postgresql://postgres:postgres@host.docker.internal:54322/postgres` (Modo A, Supabase CLI on host). Modo B remains documented as an alternative for offline work but is not the default.

### Bootstrap sequence (canonical)

```
npx supabase start              # DB + Auth + Storage live on 54322
npx supabase db reset           # runs supabase/migrations/*.sql + seed.sql
pnpm db:migrate                 # creates public.* tables, RLS, non-auth triggers
pnpm db:seed:all                # creates profiles, roles, products for seeded users
pnpm dev                        # API starts
```

Any deviation from this order breaks the trigger dependency. This is documented in `.docs/` and in `README.md`.

### Deprecation plan

| Existing file | Action |
|---------------|--------|
| `20261010000001-enable-pgcrypto.js` | Retire `create schema auth`, the `auth.users` shim, and `auth.uid()` shim. Keep the `pgcrypto` extension setup. |
| `20261010000019-create-trigger-handle-new-user.js` | Mark as deprecated. `up()` becomes a no-op (comment references the new `supabase/migrations/*` file). `down()` remains (allows legacy rollback). |
| `20261010000029-add-oauth-trigger-fallback.js` | Mark as deprecated. Same pattern. |
| `20261010000025-seed-admin-user.js` | Remove the `auth.users` insert. Keep the `public.*` inserts. |
| `20261010000026-seed-sample-products.js` | Remove the `auth.users` insert. Keep the `public.*` inserts (profile, role, products). |

These are already applied to existing dev DBs. The deprecation keeps the migration history intact for environments that have already run them.

## Consequences

### Positive
- **Ownership clarity.** Each schema has exactly one owner. The `auth` shim is retired; production no longer ships a fake schema.
- **Prod parity.** The same ownership boundary works in dev (Supabase CLI), staging (Supabase Cloud or Compose + Supabase), and prod (Supabase Cloud).
- **Trigger survives the reset.** The defensive `handle_new_user` works before and after `public.profiles` exists, so the bootstrap sequence is idempotent.
- **No data loss.** Existing dev DBs continue to work: the shim's `if not exists` guards are the same, and the deprecation comments prevent re-creation.
- **Password handling is explicit.** `supabase/seed.sql` uses `crypt()` with a runtime-injected password; the dev default is documented in `.docs/TEST-SELLER-SETUP.md`, and CI/prod never commit the password.

### Negative
- **Bootstrap ordering becomes load-bearing.** Developers must run `supabase db reset` before `pnpm db:migrate`. Documented; the `README.md` will link to it. A pre-flight script can be added later.
- **The trigger is a no-op during reset.** A developer who runs only `supabase db reset` and inspects the seeded seller will see no `public.profiles` row yet. This is expected — the profiles are created by `pnpm db:seed:all`. Documented.
- **Modo B (`postgres:17-alpine` container only) is no longer the default.** Developers who want to work fully offline must either run `npx supabase start` or accept that `db:migrate` will fail without the `auth` shim (retired). A `docker-compose` profile with `gotrue` could restore Modo B later; deferred.

### Neutral
- **`supabase/seed.sql` is new.** It seeds `auth.users` only. `public.*` seeds stay in Sequelize.
- **Existing Sequelize migrations 19/29/25/26 are deprecated, not deleted.** Migration history is preserved.
- **`public.profiles` FK to `auth.users` remains.** It works because `auth` and `public` share the same database.

## Alternatives Considered

| Alternative | Why rejected |
|-------------|--------------|
| **Option 1 — Keep the shim (status quo)** | Production lacks the real `auth` schema. The trigger and seeders fail there. The shim masks the problem. |
| **Option 3 — Two Postgres instances** | No FK between `auth.users` and `public.profiles`. Requires webhook/event sync. Doubles operational surface. Deferred as a potential future refactor (see Future Work). |
| **Move all migrations to `supabase/migrations/`** | Loses Sequelize as a migration tool. Massive refactor. Not aligned with team experience. |
| **Skip the trigger entirely, use Supabase webhook** | Webhook delivery is at-least-once; idempotency must be designed. More complex. Deferred to Option 3 evaluation. |
| **Commit a default password in `supabase/seed.sql`** | Not acceptable in CI/prod. Password must be injected. Local default documented separately. |

## Future Work

- **Modo B (fully containerized) with Supabase Auth:** add `gotrue` to compose. Restores offline dev. Deferred.
- **Option 3 — two Postgres instances:** revisit if Supabase Cloud Auth latency or vendor lock-in becomes a concern. Requires a webhook/event sync for `handle_new_user`.
- **Bootstrap pre-flight script:** `scripts/bootstrap.sh` that enforces the ordering and reports missing steps. Deferred.
- **Cleanup migration to drop the `auth` shim** on existing dev DBs. Deferred; current deprecation is sufficient.
- **Profile consistency test:** an integration test that asserts every `auth.users` row created via `supabase/seed.sql` has a matching `public.profiles` row after `pnpm db:seed:all`. Deferred.

## References
- [SP-19: Supabase Auth Schema Ownership and Bootstrap Sequence](../../Methodology/Spikes-and-PoC/SP-19-Supabase-Schema-Ownership)
- [ADR-003: Authentication Provider](ADR-003-Authentication-Provider)
- [ADR-010: Image Storage](ADR-010-Image-Storage)
- [ADR-016: Containerization](ADR-016-Containerization)
- [API-Design](../API-Design)
- [Security](../Security)
- [Data Model](../Data-Model)
