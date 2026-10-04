---
title: SP-02-Database
---
# Spike SP-02 — Database

## Objective
Determine the optimal database for the Qatu Marketplace backend, evaluating **PostgreSQL**, **MongoDB**, and other viable alternatives against project requirements, team skills, timeline, and long-term maintainability.

## Timebox
- Start: 2026-10-03 22:50
- End: 2026-10-03 22:55
- Duration: 5 minutes

## Participants
- Agustín Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Context & Constraints
- **SQLite is explicitly prohibited** per project rules
- Backend stack: JavaScript / Node.js + Express.js
- ORM preference: Sequelize (aligned with course materials and team familiarity)
- Core domain: marketplace with users, products, sellers, orders, payments, inventory, reviews, messaging — strongly transactional
- Deployment target: Render or similar platform — PostgreSQL is first-class supported
- Sprints: 1-week cadence — setup speed and developer experience matter

## Options Considered
1. **PostgreSQL** — Relational RDBMS with JSONB for semi-structured data
2. **MongoDB** — Document-oriented NoSQL
3. **Not selected**: MySQL, MariaDB, Cassandra, Redis (evaluated but not prioritized — Redis recommended only for caching, not primary persistence)

## Comparison Findings

| Criterion | PostgreSQL | MongoDB |
|---|---|---|
| **Domain fit** | Excellent — marketplace entities (users → orders → line items → inventory) are inherently relational; foreign keys model naturally | Document model fits catalog well but relationships need manual `$lookup` or embedded duplication |
| **ACID & Transactions** | Full multi-table ACID native; no time limits; atomic order+payment+inventory updates out of the box | Multi-document transactions available since v4.0 — performance overhead; hard 60-second limit |
| **Data Integrity** | DB-enforced FKs, constraints, cascades — prevents orphaned orders, mismatched inventory | Application-level enforcement only — developer must write consistency logic; higher bug risk |
| **Complex Queries & Reporting** | Native JOINs, CTEs, window functions, aggregate functions — fast, readable, standard SQL | `$lookup` is limited/slower; aggregation pipeline is powerful but verbose, proprietary, steeper learning curve |
| **Schema Flexibility** | Strict schema by default + **JSONB** columns for dynamic data (product specs, attributes, variants) — best of both worlds | Schema-less design — rapid iteration but implicit contracts drift; validation is app responsibility |
| **Search** | Built-in `tsvector` / full-text indexing — fast product search without extra services | Atlas Search requires paid MongoDB Atlas; self-hosted options are limited |
| **Scalability** | Vertical + read replicas + partitioning; Citus for distributed scale — more than enough for Qatu scope | Native sharding — designed for massive horizontal scale, overkill for this project |
| **Stack Integration** | Sequelize, Prisma, TypeORM — all mature; first-class JSONB support; Render deploys in 1 click | Mongoose ODM — popular but schema enforcement is manual; Atlas-only features limit free hosting |
| **License & Hosting** | PostgreSQL License (permissive) — every cloud, free tier available | SSPL — restrictive; production features locked to Atlas |
| **Empirical Performance** | Faster for transactional & analytical queries in e-commerce studies — 1.6×–15.1× speedup on complex joins/reporting | Faster for simple document writes/reads — but marketplace workloads are *dominated* by relational operations |

## Recommendation
**DECISION: PostgreSQL with JSONB columns**

### Rationale
- Your core business logic — orders, payments, inventory deduction — **requires atomic multi-step transactions**. PostgreSQL does this natively and reliably.
- JSONB gives you **document flexibility exactly where you need it** (product attributes, metadata) without sacrificing integrity everywhere else.
- Reporting & seller analytics are straightforward in standard SQL — no proprietary pipeline syntax to learn.
- Sequelize is your ORM — excellent PostgreSQL support, widely documented, matches course examples.
- Render & free-tier hosting options are abundant and permissively licensed.
- Team already prefers PostgreSQL — consensus accelerates implementation.
- MongoDB’s strengths (massive horizontal scale, loose schema) are **not requirements** for your project scope; its weaknesses (integrity enforcement, transaction limits, licensing) are meaningful risks.

## Decision
**APPROVED: PostgreSQL**
- Adopted: 2026-10-03
- ORM: Sequelize
- Pattern: normalized relational schema; JSONB for dynamic/variable attributes
- Migration tooling: built into Sequelize
- Caching layer: Redis may be added later as complementary, not primary

## References
- ADR-002: Database
- Kuszera et al. — Comparative Read Performance Analysis of PostgreSQL and MongoDB in E-Commerce (MDPI)
- Instaclustr — PostgreSQL vs MongoDB: 10 Key Differences
- SD4 Course Materials — Qatu Marketplace Definition