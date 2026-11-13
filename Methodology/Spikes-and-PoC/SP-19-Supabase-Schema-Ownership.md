---
title: SP-19-Supabase-Schema-Ownership
---
# Spike SP-19: Supabase Auth Schema Ownership and Bootstrap Sequence

## Objective
Define the ownership boundary between Supabase-managed schemas (`auth`, `storage`) and the Sequelize-managed `public` schema. Resolve the current hybrid state where Sequelize migrations (a) create a fake `auth` schema shim, (b) install triggers on `auth.users`, and (c) seed rows directly into `auth.users`. Document a canonical bootstrap sequence that works in dev (Supabase CLI on host) and prod (Supabase Cloud) without shipping a fake auth schema to production.

## Timebox
- Date: 2026-11-13
- Scope: Architectural decision + documented migration plan. Implementation is out of scope.

## Participants
- Alejandro Botina (@CodeWithBotinaOficial)
- Agustín Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)

## Context

Supabase provides two managed schemas — `auth` (Auth) and `storage` (Storage) — that are maintained by Supabase itself. The application owns a third schema, `public`, for domain tables (profiles, products, orders, etc.).

The current `api` repository violates this ownership in three ways:

1. **Schema shim.** `src/infrastructure/persistence/migrations/20261010000001-enable-pgcrypto.js` conditionally runs `create schema auth`, then creates a minimal `auth.users` table (only `id`, `email`, `raw_user_meta_data`, timestamps) and an `auth.uid()` function. This shim exists so that subsequent Sequelize migrations (and their RLS policies that reference `auth.uid()`) can run against a bare Postgres instance without Supabase. In Supabase CLI or Cloud mode, the real `auth` schema exists, and the `if not exists` guards skip the shim — but the shim is still in the repo, silently available to any environment that lacks Supabase.

2. **Cross-schema triggers.** `20261010000019-create-trigger-handle-new-user.js` and `20261010000029-add-oauth-trigger-fallback.js` create an `AFTER INSERT` trigger on `auth.users` that inserts rows into `public.profiles` and `public.user_roles`. The trigger function is `public.handle_new_user()`. Functionally correct, but the trigger installation runs through Sequelize CLI (`db:migrate`), meaning the "owner" of `auth.users` and the tool that touches it differ.

3. **Cross-schema seeders.** `20261010000025-seed-admin-user.js` and `20261010000026-seed-sample-products.js` insert directly into `auth.users`. Again: functional against the shim or against Supabase CLI, but the seeder *is not supposed to* write to `auth.*`.

There is also a fourth, unrelated bug: `supabase/config.toml` declares `[db.seed] enabled = true` with `sql_paths = ["./seed.sql"]`, but `supabase/seed.sql` does not exist. `npx supabase db reset` on a clean machine is expected to fail or warn about the missing seed.

## Options Considered

### Option 1 — Status quo (hybrid shim)
- Keep the `auth` shim in `20261010000001-enable-pgcrypto.js`.
- Keep triggers and seeders where they are.
- Keep `.env.example` default pointing at the App `postgres` container (Modo B hybrid).
- **Pros:** Zero migration work. Today's dev experience unchanged.
- **Cons:** `auth.users` in production does not exist unless Supabase Cloud provisions it. The shim masks the lack of a real Auth schema. The trigger and seeder only work if `DATABASE_URL` points to a database that has (a) the shim and (b) a real `auth.users` — which is only true in dev, not in prod. Any production migration will fail to install the trigger.

### Option 2 — One Postgres, two schemas, ownership by origin (proposed)
- Dev: `npx supabase start` provides the real `auth` + `storage` schemas in a local Postgres on `54322`.
- `DATABASE_URL` points at that same Postgres (Modo A default).
- **Supabase owns:** `auth.*`, `storage.*`. Only `supabase/migrations/*.sql` and `supabase/seed.sql` may touch these schemas.
- **Sequelize owns:** `public.*`. Only `src/infrastructure/persistence/migrations/*.js` and `src/infrastructure/persistence/seeders/*.js` may touch `public.*`.
- **FK cross-schema:** `public.profiles.id → auth.users.id` is allowed because `auth` and `public` are schemas in the same PostgreSQL database.
- **Cross-schema trigger:** `handle_new_user` moves to `supabase/migrations/*.sql`. It becomes **defensive**: it checks whether `public.profiles` exists before doing anything. This is required because `npx supabase db reset` runs the Supabase migrations **before** `pnpm db:migrate` creates `public.profiles`.
- **Cross-schema seeders:** `auth.users` inserts move to `supabase/seed.sql`. The `public.profiles` and `public.user_roles` rows for the seeded seller and admin are created by a new Sequelize seeder that runs after `pnpm db:migrate`.
- **Prod parity:** Supabase Cloud provides the real `auth` + `storage` schemas. `DATABASE_URL` points at Supabase Cloud Postgres. `supabase db push` (or the deploy pipeline) applies `supabase/migrations/*.sql`. `pnpm db:migrate` runs against the same DB. Same ownership boundary, same trigger, same seed pattern (with a real password injected via env var, not committed).
- **Pros:** Clean ownership; works in dev and prod; no shim in production; FK works; the trigger for future signups is installed by the schema owner.
- **Cons:** Requires removing the shim; requires new defensive logic in the trigger; requires a new Sequelize seeder for the seller/admin profiles; requires editing `20261010000001-enable-pgcrypto.js` (retire `create schema auth`) and deprecating `20261010000019` + `20261010000029`.

### Option 3 — Two separate Postgres instances
- Supabase Cloud (Auth + Storage) and a separate App Postgres (`public.*`).
- **Pros:** Complete isolation; each schema is physically separated.
- **Cons:** No FK between `auth.users.id` and `public.profiles.id`. The Auth trigger cannot exist because it needs to write to `public.*` in a different instance. Requires a webhook/event sync from Supabase Auth to the API. Also doubles the operational surface.

## Investigation

### Findings

1. **The `auth` shim is the linchpin.** It is what lets every current Sequelize migration run on a bare `postgres:17-alpine`. Removing it without changing the bootstrap sequence breaks `pnpm db:migrate` in Modo B. Changing the default to Modo A makes the shim unnecessary.

2. **The trigger is the only true cross-schema dependency.** Everything else can be classified cleanly: `public.*` tables and RLS belong to Sequelize; `storage.objects` policies belong to Supabase; `auth.users` triggers belong to Supabase. The `handle_new_user` trigger is the only object that **must** live in `auth.*` while writing to `public.*`.

3. **Bootstrap order is the crux.** `npx supabase db reset` runs before `pnpm db:migrate`. The Supabase-owned trigger must run without `public.profiles` existing. The Sequelize-owned schema must run without `auth.users` being a shim. The only clean sequence is:
   ```
   npx supabase start          # DB + Auth + Storage live on 54322
   npx supabase db reset       # creates auth.*, storage.*, runs supabase/migrations/*.sql + seed.sql
   pnpm db:migrate             # creates public.* tables, RLS, and non-auth triggers
   pnpm db:seed:all            # creates profiles, roles, products for the seeded seller/admin
   pnpm dev                    # API starts
   ```
   Any deviation (e.g. running `pnpm db:migrate` first) breaks the trigger dependency.

4. **Trigger defense pattern.** The trigger must be a no-op when `public.profiles` is absent:
   ```sql
   if not exists (
     select 1 from information_schema.tables
     where table_schema = 'public' and table_name = 'profiles'
   ) then
     return new;
   end if;
   ```
   This makes `supabase db reset` idempotent even before `pnpm db:migrate`. After `pnpm db:migrate` creates `public.profiles`, the trigger picks it up automatically for the next signup.

5. **The seeded seller/admin do not get a profile from the trigger.** They are inserted into `auth.users` during `supabase db reset`, before `public.profiles` exists. A Sequelize seeder must explicitly create their profile and role rows. This is a one-time migration concern, not a runtime bug.

6. **`DATABASE_URL` default.** The current `.env.example` default points at `postgres:5432` (Modo B hybrid). Under Option 2, the default changes to `host.docker.internal:54322` (Supabase CLI, Modo A). This is documented in the sample.

### Adjacent problems captured here (do not lose them)

- **`supabase/seed.sql` missing.** Configures the file but the file does not exist. Fix by adding it as part of Option 2.
- **`product-images` bucket missing.** No section in `supabase/config.toml`, no policy migration. Needed for US-16 images.
- **Avatars OAuth upload bug.** Reported symptom; root cause not yet confirmed by static analysis. The most likely candidates (per Prompt 2A) are: (a) shared Supabase client falls back to the anon key if `SUPABASE_SERVICE_ROLE_KEY` is not set, and the storage policy rejects anon uploads; (b) a cookie-authenticated POST without a matching CSRF header is rejected with 403 before reaching the controller. Resolution deferred to implementation.
- **Image URL strategy (SP-18 + ADR-019).** Independent decision; already merged. Option 2 makes no assumptions about it.

## Recommendation

**Adopt Option 2 with Modo A as the default.** It is the smallest change that (a) removes the shim from production, (b) keeps the FK between `auth.users` and `public.profiles`, (c) keeps the trigger for future signups, and (d) works in dev, staging, and prod with the same ownership boundary.

Specifically:
1. **Default `DATABASE_URL`** points at Supabase CLI on `54322` in `.env.example` (Modo A default).
2. **Remove the `auth` shim** from `20261010000001-enable-pgcrypto.js`. Keep the `pgcrypto` extension setup — it is still needed by other RLS policies.
3. **Move the trigger** to `supabase/migrations/YYYYMMDDHHMMSS_handle_new_user_trigger.sql` with the defensive guard. Deprecate `20261010000019` and `20261010000029` (keep them as no-op migrations with a deprecation comment, so already-migrated environments don't break).
4. **Add `supabase/seed.sql`** with the seeded seller (`seller@example.qatu.pe`, password injected via env var or psql variable `:'seller_password'`; a default password for local dev is allowed but must be documented in `docs/TEST-SELLER-SETUP.md`) and the admin (`admin@example.qatu.pe` or similar — same password-injection policy).
5. **Add a Sequelize seeder** that creates `public.profiles` and `public.user_roles` for the seeded seller and admin (idempotent).
6. **Deprecate `20261010000025-seed-admin-user.js` and `20261010000026-seed-sample-products.js`** auth.users-insert blocks. Keep the `public.*` blocks.
7. **Bootstrap sequence** documented in `.docs/` and referenced from `README.md`.

## Decision
**Accepted.** See ADR-020.

## Date
2026-11-13

## References
- [ADR-020: Database Topology and Schema Ownership](../../Architecture/ADR/ADR-020-Database-Topology-and-Schema-Ownership)
- [ADR-003: Authentication Provider](../../Architecture/ADR/ADR-003-Authentication-Provider)
- [ADR-010: Image Storage](../../Architecture/ADR/ADR-010-Image-Storage)
- [ADR-016: Containerization](../../Architecture/ADR/ADR-016-Containerization)
- [API-Design](../../Architecture/API-Design)
- [Architecture/Security](../../Architecture/Security)
