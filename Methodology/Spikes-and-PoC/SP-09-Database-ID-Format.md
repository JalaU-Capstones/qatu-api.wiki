---
title: SP-09-Database-ID-Format
---
# Spike SP-09: Database ID Format

## Objective
Determine the optimal primary key format for Qatu Marketplace's PostgreSQL database, considering integration with Supabase Auth (`auth.uid()`), Row Level Security (RLS) policies, foreign key performance, and compatibility with the existing stack (Sequelize, JavaScript, JSONB).

## Timebox
Start: 2026-10-09 10:00  
End: 2026-10-09 11:30  
Duration: 90 minutes  

## Participants
- Agustin Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Options Considered
1. **UUID v4 (random)** — `uuid` type, default `gen_random_uuid()`
2. **UUID v7 (time-ordered)** — `uuid` type, requires `pg_uuidv7` extension or `uuid_generate_v7()`
3. **BIGINT Identity** — `bigint generated always as identity` (SQL-standard)
4. **ULID** — requires `pgx_ulid` or `pg_ulid` extension
5. **Time-prefixed TEXT** — `text` with concatenated timestamp + UUID (no extension needed)

## Investigation
The Qatu Marketplace database must integrate with Supabase Auth, which uses UUID as the user ID type. All foreign keys referencing `auth.users(id)` must be UUID. For other tables, the team is free to choose.

The following criteria were used for comparison:

- Supabase compatibility (Auth integration, RLS, client libraries)
- Performance (index size, insert locality, join speed)
- Storage footprint (primary key + foreign keys + indexes)
- Security (ID enumeration, information leakage)
- Developer experience (generation, debugging, JavaScript interoperability)
- Extension dependency (does it require a Postgres extension not enabled by default?)
- Migration complexity
- Suitability for a marketplace with 7-week timeline

## Findings

### Comparison Matrix

| Criterion | UUID v4 | UUID v7 | BIGINT Identity | ULID | Time-prefixed TEXT |
|-----------|---------|---------|-----------------|------|--------------------|
| **Supabase compatibility** | Native | Requires `pg_uuidv7` | Native | Requires `pgx_ulid` | Native |
| **`auth.uid()` compatibility** | Excellent | Excellent | Not compatible (must cast) | Not compatible | Not compatible |
| **Storage (PK)** | 16 bytes | 16 bytes | 8 bytes | 16 bytes | ~50 bytes |
| **Storage (FK)** | 16 bytes | 16 bytes | 8 bytes | 16 bytes | ~50 bytes |
| **Index size (vs BIGINT)** | ~2x | ~2x | 1x | ~2x | ~4x |
| **Insert locality** | Random (fragmented) | Sequential (good) | Sequential (best) | Sequential | Sequential |
| **Index fragmentation** | High | Low | None | Low | Low |
| **Enumeration risk** | Low | Low (timestamp leaks) | High | Medium (timestamp leaks) | Medium |
| **Client-side generation** | Yes | Yes | No | Yes | Yes |
| **JavaScript interoperability** | Excellent (`crypto.randomUUID()`) | Good | Number (precision risk) | Good | String |
| **Extension required** | No (`pgcrypto` enabled) | Yes (`pg_uuidv7`) | No | Yes (`pgx_ulid`) | No |
| **Sequelize support** | Native (`DataTypes.UUID`) | Native (`DataTypes.UUID`) | Native (`DataTypes.BIGINT`) | Custom type needed | Native (`DataTypes.TEXT`) |
| **Migration complexity** | Low | Medium | Low | Medium | Low |

### Key Observations

**UUID v4 (Supabase default):**
- Supabase enables `pgcrypto` by default, so `gen_random_uuid()` is available without additional extensions.
- `auth.uid()` returns a UUID, so foreign keys to `auth.users` are UUID regardless of the choice for other tables.
- Random ordering causes index fragmentation and insert locality problems. At 50 million rows, a bulk insert takes ~20 minutes with UUIDv4 versus ~1.8 minutes with time-ordered UUID, and the index is ~25% smaller with time-ordered IDs.
- A study found that UUIDv4 primary keys required 8,535,628 more buffer pages than BIGINT on a 10-million-row table, corresponding to ~68 GB of additional data traversal.
- Supabase's own best-practices documentation recommends avoiding random UUIDs (v4) as primary keys on large tables due to index fragmentation.

**UUID v7 (time-ordered):**
- Time-ordered UUIDs solve the index fragmentation problem of v4. In benchmarks, UUIDv7 matched BIGINT on buffer page counts almost exactly.
- UUIDv7 is binary compatible with ULIDs but is part of the official UUID RFC, ensuring long-term support.
- Requires the `pg_uuidv7` extension, which is **not enabled by default** in Supabase. This is a dependency the team must manage in migrations.
- Supabase's best-practices documentation explicitly recommends UUIDv7 for distributed systems needing time-ordered UUIDs.

**BIGINT Identity:**
- SQL-standard, 8 bytes, sequential, and the most efficient primary key for single-database applications.
- **Incompatible with `auth.uid()`**: `auth.uid()` returns UUID, so any table referencing `auth.users` must use UUID. If the team uses BIGINT for other tables, joins between user-related tables and non-user tables require casting or mapping, adding complexity.
- Enumeration risk: sequential integers leak the number of records and allow attackers to enumerate `/orders/1001`, `/orders/1002`, etc.. This is a defense-in-depth concern, mitigated by RLS but not eliminated.

**ULID:**
- Time-ordered, 26-character string, lexicographically sortable.
- Requires a third-party extension (`pgx_ulid` or `pg_ulid`) that is **not part of Supabase's managed extensions**. The team would need to install and maintain it, which adds deployment complexity.
- The ULID specification is not standardized under an RFC and has seen limited stewardship.
- Supabase's community has requested `pgx_ulid` support, but it is not natively available.

**Time-prefixed TEXT:**
- No extension needed, but storage footprint is ~3x larger than UUID and ~6x larger than BIGINT.
- Not recommended for a relational database with many foreign keys.

### Recommendation

**UUID v4 with `gen_random_uuid()` is recommended for Sprint 1**, with a **migration path to UUID v7 planned for Sprint 3** if performance benchmarks indicate a need.

This recommendation is based on the following:

1. **Supabase compatibility is non-negotiable for user-related tables.** `auth.uid()` returns UUID, so `profiles.id` and any foreign key to `auth.users` must be UUID. Using UUID for all tables maintains consistency and avoids casting.

2. **UUID v4 works out of the box.** `pgcrypto` is enabled by default in Supabase, and `gen_random_uuid()` is available without extensions. This reduces setup time in Sprint 1, when the team is already learning Supabase, Sequelize, and RabbitMQ.

3. **The fragmentation concern is real but manageable at the project scale.** The Qatu Marketplace is a capstone project with expected data volumes far below the 50-million-row threshold where UUIDv4 performance degrades. The team can monitor performance in Sprint 6 and migrate to UUID v7 if needed.

4. **UUID v7 is the long-term target.** If the team has time in Sprint 3 or 4, enabling `pg_uuidv7` and switching new tables to UUID v7 is a straightforward migration that improves insert locality without changing the ID type (both are `uuid`).

5. **BIGINT is rejected** because it is incompatible with `auth.uid()` and introduces enumeration risk. The performance benefit does not outweigh the integration complexity and security trade-off.

6. **ULID is rejected** because it requires a third-party extension not available in Supabase's managed environment, adding deployment risk for a 7-week project.

This recommendation is preliminary and must be confirmed by the team during the spike session.

## Decision
Accepted. The team agrees to use **UUID v4 with `gen_random_uuid()`** for all tables in Sprint 1. The team will evaluate a migration to UUID v7 in Sprint 3 if performance benchmarks indicate a need.

## Date
2026-10-09

## References
- ADR-009: Database ID Format
- Supabase Primary Key Best Practices: https://supabase.com/docs/guides/database/tables
- Supabase Row Level Security: https://supabase.com/docs/guides/database/postgres/row-level-security
- Supabase `uuid-ossp` extension: https://supabase.com/docs/guides/database/extensions/uuid-ossp
- UUID vs BIGINT Primary Keys for Self-Hosted Supabase: https://www.supascale.app/blog/uuid-vs-bigint-primary-keys-for-selfhosted-supabase
- UUID Primary Key Benchmark (PostgreSQL 18): https://github.com/kkm-horikawa/uuid-primary-key-benchmark
- When UUIDs Break Your Database (Zenodo): https://zenodo.org/records/19034540
- PostgreSQL `pg_uuidv7` extension: https://github.com/fboulnois/pg_uuidv7
- Architecture/Data-Model
- ADR-002: Database
- ADR-003: Authentication Provider