---
title: ADR-002-Database
---
# ADR-002 — Database

## Status
**Accepted** · 2026-10-03

## Context
The Qatu Marketplace backend requires a persistent database. SQLite is prohibited. The team initially favors PostgreSQL; MongoDB was evaluated as an alternative.

The marketplace domain includes:
- Users (buyers, sellers, admins)
- Product catalog with categories, attributes, pricing
- Inventory management
- Orders with line items, payments, status tracking
- Seller statistics, revenue reports, search
- Messaging and reviews

The chosen stack is **JavaScript / Node.js + Express.js**. ORM preference is **Sequelize**. Deployment is targeted for Render or equivalent platforms. Project duration: ~7 sprints (Oct 6 – Nov 24, 2026).

## Decision
**Use PostgreSQL with JSONB columns for semi-structured data.**

### Rationale
| Factor | Why PostgreSQL |
|---|---|
| **Transactional integrity** | Orders, payments, and inventory updates must be atomic — PostgreSQL enforces this natively across multiple tables |
| **Relational fit** | User → order → line item → product relationships are the core of the system — normalized design is simple, robust, and self-documenting |
| **Flexibility where needed** | JSONB columns store variable product attributes, specifications, and metadata without giving up schema control elsewhere |
| **Search & Reporting** | Built-in full-text search + standard SQL joins/aggregates = no external services or proprietary query languages |
| **Ecosystem alignment** | Sequelize has excellent, battle-tested PostgreSQL support; matches academic examples |
| **Deployment** | One-click provisioning on Render; free-tier options widely available; permissive license |
| **Team consensus** | Initial preference aligns with technical findings — accelerates delivery |
| **Performance** | Empirical studies confirm PostgreSQL outperforms NoSQL alternatives on e-commerce workloads |

## Consequences

### Positive 
- Atomic order processing: payment success → inventory deduction → order creation all succeed or fail together
- Database-enforced integrity — no manual consistency checks in application code
- Standard SQL skill — transferable, widely documented, team likely already has basics
- JSONB provides document flexibility for evolving catalog attributes
- Sequelize migrations = versioned schema changes across all environments
- No vendor lock-in — migrate between providers freely

### Tradeoffs & Mitigations 
| Challenge | Mitigation |
|---|---|
| Schema changes require migrations | Use Sequelize migration system; keep changes small and atomic per sprint |
| Learning PostgreSQL specifics | Start simple; add indexes, constraints, and JSONB features gradually; reference course examples |
| Horizontal scaling at extreme growth | Not within project scope; read replicas or Citus are available if needed later |
| No built-in automatic sharding | Irrelevant for Qatu’s projected data volume |

### Alternatives Rejected
| Alternative | Reason |
|---|---|
| **MongoDB** | Referential integrity is developer responsibility; transaction limits; SSPL licensing; reporting pipeline is verbose & proprietary |
| **MySQL / MariaDB** | Functional but inferior JSON support; fewer advanced features; team preference is PostgreSQL |
| **Cassandra** | Designed for high-write time-series data; poor fit for transactional orders and complex queries |
| **Redis** | Excellent for caching/sessions but not a persistent primary database |

## Implementation Notes
- **ORM**: Sequelize — define models, associations, and migrations
- **Primary pattern**: normalized tables with foreign keys
- **Dynamic data**: `product.attributes` → JSONB column
- **Search**: PostgreSQL `tsvector` or application-level filtering initially; optimize with indexes as data grows
- **Connection**: environment variables; `pg` driver via Sequelize
- **Hosting**: Render PostgreSQL, Supabase, or ElephantSQL (free tier options)

## Team
- Agustín Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## References
- Spike SP-02: Database
- Kuszera et al. — Comparative Read Performance Analysis of PostgreSQL and MongoDB in E-Commerce (MDPI)
- SD4 Course Materials — Qatu Marketplace Definition
- GitLab Repo: api — https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api