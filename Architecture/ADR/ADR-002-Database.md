---
title: ADR-002-Database
---
# ADR-002: Database

## Status
Proposed

## Date
October 3, 2026  

## Context
The Qatu Marketplace project requires a database for persistence. SQLite is not allowed. The team's initial preference is PostgreSQL, with MongoDB as a secondary option. A spike (SP-02) was conducted to evaluate both options against criteria including data model fit, ACID transactions, relational integrity, query flexibility, schema evolution, scalability, and ecosystem maturity.

## Decision
TBD. Based on the spike findings, PostgreSQL with JSONB columns for semi-structured data is the preliminary recommendation, pending team confirmation.

## Consequences

### If PostgreSQL is chosen:
- Strong consistency guarantees for orders, payments, and inventory without application-level workarounds.
- Native multi-table ACID transactions ensure that order placement, inventory updates, and payment records are atomic.
- Foreign keys and constraints enforce relational integrity at the database level.
- Complex queries for reporting and analytics are handled natively with SQL joins, window functions, and CTEs.
- JSONB columns provide document flexibility for product attributes and variant metadata.
- The team must learn or reinforce SQL and PostgreSQL-specific features (JSONB, indexing strategies).
- Horizontal scaling at very large scale requires additional tools (Citus) or careful partitioning, but this is not expected to be a constraint for the project scope.

### If MongoDB is chosen:
- Flexible schema allows rapid iteration on product catalog structure.
- Native sharding provides horizontal scalability out of the box.
- Multi-document transactions are available but carry performance overhead and a 60-second time limit.
- Referential integrity must be enforced in application code, increasing the risk of data inconsistencies.
- Complex queries for reporting and analytics require the aggregation pipeline, which is verbose and has a steeper learning curve.
- The SSPL license may limit hosting options outside MongoDB Atlas.

## Alternatives Considered
- MongoDB
- MySQL
- MariaDB
- Cassandra
- Redis (as a complement, not a primary database)

## References
- Spike SP-02: Database
- Kuszera et al. Comparative Read Performance Analysis of PostgreSQL and MongoDB in E-Commerce (MDPI)
- OrchestKit ADR: Database Selection for E-Commerce Platform (GitHub)