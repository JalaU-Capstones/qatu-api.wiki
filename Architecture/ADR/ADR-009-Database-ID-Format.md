---
title: ADR-009-Database-ID-Format
---
# ADR-009: Database ID Format

## Status
Accepted

## Date
2026-10-09

## Context
The Qatu Marketplace database must integrate with Supabase Auth, which uses UUID as the user ID type. `auth.uid()` returns a UUID, and all foreign keys referencing `auth.users(id)` must be UUID. The team needs to choose a primary key format for all application tables that balances Supabase compatibility, performance, storage, security, and developer experience. A spike (SP-09) was conducted to evaluate UUID v4, UUID v7, BIGINT Identity, ULID, and time-prefixed TEXT.

## Decision
The team adopts **UUID v4 with `gen_random_uuid()`** as the primary key format for all tables in Sprint 1.

- All tables use `id uuid primary key default gen_random_uuid()`.
- Foreign keys to `auth.users(id)` are `uuid`.
- Foreign keys between application tables are `uuid`.
- `pgcrypto` is enabled by default in Supabase, so `gen_random_uuid()` is available without additional extensions.

The team will **evaluate a migration to UUID v7** in Sprint 3 if performance benchmarks (k6, database query analysis) indicate that index fragmentation is impacting insert or query performance. The migration would require enabling the `pg_uuidv7` extension and changing the default for new tables. Existing UUID v4 values remain valid.

### SQL Pattern for Migrations

```sql
-- Enable the extension (already available in Supabase)
create extension if not exists "pgcrypto";

-- Example table
create table profiles (
  id uuid primary key default gen_random_uuid(),
  username text unique not null,
  full_name text,
  avatar_url text,
  bio text,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- Foreign key to auth.users
alter table profiles
  add constraint profiles_id_fkey
  foreign key (id) references auth.users(id) on delete cascade;

-- RLS policy using auth.uid()
alter table profiles enable row level security;

create policy "Users can view own profile"
on profiles for select
using (auth.uid() = id);

create policy "Users can update own profile"
on profiles for update
using (auth.uid() = id);
```

## Consequences

### Positive
- **Native Supabase compatibility:** `auth.uid()` returns UUID, so foreign keys to `auth.users` are UUID without casting. RLS policies work directly with `auth.uid() = id`.
- **No extension dependency in Sprint 1:** `pgcrypto` is enabled by default in Supabase, so `gen_random_uuid()` works immediately.
- **Client-side generation:** UUIDs can be generated in JavaScript using `crypto.randomUUID()`, which is useful for optimistic UI updates and offline-first scenarios.
- **No enumeration risk:** UUIDs are not sequential, preventing attackers from guessing IDs or inferring record counts from URLs.
- **Sequelize support:** Sequelize has native `DataTypes.UUID` support, so no custom type or plugin is needed.
- **Consistency:** All tables use the same ID type, simplifying joins and foreign key relationships.
- **Migration path to UUID v7:** If performance requires it, switching to UUID v7 is a default change, not a type change. Existing UUID v4 values remain valid.

### Negative
- **Index fragmentation:** Random UUID v4 values cause scattered inserts, leading to index fragmentation and reduced insert locality. At large scale (50M+ rows), this significantly impacts performance.
- **Storage footprint:** UUID is 16 bytes versus 8 bytes for BIGINT. Every primary key, foreign key, and index carries this overhead. For a project of this scale, this is acceptable.
- **Readability:** UUIDs are harder to read and debug than sequential integers. Developers cannot infer creation order or count from an ID.
- **Performance at scale:** If the marketplace grows beyond the capstone project's expected data volume, UUID v4 may become a bottleneck. This is mitigated by the UUID v7 migration path.

### Neutral
- The team can still use `created_at` timestamps for ordering. The ID is not used for time-based queries.
- The migration to UUID v7, if needed, will be documented as a separate ADR and spike.

## Alternatives Considered

### UUID v7 (Time-Ordered)
- **Pros:** Solves index fragmentation; matches BIGINT insert locality; part of the official UUID RFC.
- **Cons:** Requires `pg_uuidv7` extension, which is not enabled by default in Supabase; adds a dependency in Sprint 1.
- **Decision:** Deferred. Evaluated in Sprint 3 if performance requires it.

### BIGINT Identity
- **Pros:** Smallest storage (8 bytes), sequential inserts, best performance for single-database applications.
- **Cons:** Incompatible with `auth.uid()` (UUID); requires casting or mapping for user-related tables; enumeration risk.
- **Decision:** Rejected due to Supabase Auth integration complexity and security concerns.

### ULID
- **Pros:** Time-ordered, lexicographically sortable, no fragmentation.
- **Cons:** Requires third-party extension (`pgx_ulid` or `pg_ulid`) not available in Supabase's managed environment; spec has limited stewardship.
- **Decision:** Rejected due to extension dependency and deployment risk.

### Time-Prefixed TEXT
- **Pros:** No extension needed; sortable.
- **Cons:** ~3x larger than UUID; ~6x larger than BIGINT; inefficient for foreign keys.
- **Decision:** Rejected due to storage overhead.

## References
- Spike SP-09: Database ID Format
- Architecture/Data-Model
- Architecture/Security
- ADR-002: Database
- ADR-003: Authentication Provider
- Supabase Primary Key Best Practices: https://supabase.com/docs/guides/database/tables
- Supabase Row Level Security: https://supabase.com/docs/guides/database/postgres/row-level-security
- UUID vs BIGINT Primary Keys for Self-Hosted Supabase: https://www.supascale.app/blog/uuid-vs-bigint-primary-keys-for-selfhosted-supabase
- UUID Primary Key Benchmark (PostgreSQL 18): https://github.com/kkm-horikawa/uuid-primary-key-benchmark
- When UUIDs Break Your Database (Zenodo): https://zenodo.org/records/19034540