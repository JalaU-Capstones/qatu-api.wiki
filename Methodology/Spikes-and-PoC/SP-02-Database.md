---
title: SP-02-Database
---
# Spike SP-02: Database

## Objective
Determine whether the Qatu Marketplace backend should use PostgreSQL, MongoDB, or another database, based on the project requirements, team skills, and long-term maintainability.

## Timebox
Start: 22:50  
End: 22:55  
Duration: 5 Minutes  

## Participants
- Agustin Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Options Considered
1. PostgreSQL (relational, with JSONB support for semi-structured data)
2. MongoDB (document-oriented NoSQL)
3. Other options (MySQL, MariaDB, Cassandra, Redis) were noted but not deeply evaluated

## Investigation
The team has initial preference for PostgreSQL, with MongoDB as a secondary option. SQLite is not allowed by the project constraints.

The following criteria were used for comparison:

- Data model fit for a marketplace (users, products, orders, payments, inventory)
- ACID transactions and relational integrity
- Query flexibility and performance for complex operations (joins, aggregations, reporting)
- Schema evolution and flexibility
- Scalability and horizontal scaling
- Team familiarity and ecosystem maturity
- Integration with the chosen backend language (JavaScript/TypeScript) and ORM/ODM options

## Findings

| Criterion | PostgreSQL | MongoDB |
|-----------|------------|---------|
| Data model | Relational with JSONB for semi-structured data. Natural fit for users, orders, line items, products, inventory. | Document model (BSON). Flexible for catalogs but requires application-level enforcement for relationships. |
| ACID transactions | Full ACID, multi-table, native. No performance penalty for multi-table operations. | Multi-document transactions since 4.0, but with performance overhead and a 60-second time limit. |
| Relational integrity | Foreign keys, constraints, cascades enforced at the database level. | Application-level enforcement only. Referential integrity is the developer's responsibility. |
| Complex queries (joins, reporting, analytics) | Native JOINs, window functions, CTEs. Optimized query planner. | `$lookup` is limited and slow. Aggregation pipeline is powerful but verbose and has a steeper learning curve. |
| Schema flexibility | JSONB columns provide document flexibility where needed, without sacrificing relational integrity elsewhere. | Native document flexibility. Schema-less by default, with optional validation. |
| Horizontal scaling | Primarily vertical scaling with read replicas and partitioning. Horizontal scaling requires tools like Citus. | Native sharding with built-in load balancing. Designed for horizontal scaling. |
| Full-text search | Built-in `tsvector`/`tsquery`. | Atlas Search (requires MongoDB Atlas, paid). |
| Ecosystem maturity for e-commerce | Battle-tested in e-commerce (Shopify, Stripe). Mature ORM support (Prisma, TypeORM, Sequelize). | Common for catalogs and event logging, rare for transactional e-commerce. Mongoose ODM available. |
| License | PostgreSQL License (permissive). Hosted on every cloud. | SSPL (restrictive). Hosting options limited outside MongoDB Atlas. |

Performance studies show that for e-commerce workloads with multi-criteria queries and analytical operations involving joins and aggregations, PostgreSQL consistently maintains faster execution times than MongoDB[reference:0]. In one empirical study, PostgreSQL executed complex analytical queries 1.6 to 15.1 times faster than MongoDB, depending on the query type and data volume[reference:1]. While MongoDB can be faster for write-heavy, high-velocity ingestion and offers storage efficiency advantages, these benefits come at the expense of consistency and maintenance overhead for transactional systems[reference:2].

## Recommendation
PostgreSQL is recommended as the primary database for Qatu Marketplace, with JSONB columns used for semi-structured data such as product attributes and variant metadata. This recommendation is based on the following:

- The core domain (users, orders, line items, products, inventory) is fundamentally relational.
- Order placement requires atomic multi-table transactions (decrement inventory, create order, process payment). PostgreSQL handles this natively.
- Reporting and analytics requirements (revenue by category, order history, seller statistics) are handled directly with SQL joins, window functions, and CTEs.
- JSONB provides document flexibility for product attributes without sacrificing relational integrity.
- The team has initial preference for PostgreSQL, and the ecosystem maturity aligns with the chosen backend stack.

MongoDB remains a viable alternative if the team prioritizes rapid schema evolution and horizontal scalability above transactional consistency and relational integrity. However, for a marketplace with payments and orders, these priorities are not recommended.

This recommendation is preliminary and must be confirmed by the team during the spike session.

## Decision
TBD

## Date
October 3, 2026

## References
- ADR-002: Database
- Kuszera et al. Comparative Read Performance Analysis of PostgreSQL and MongoDB in E-Commerce (MDPI)
- OrchestKit ADR: Database Selection for E-Commerce Platform (GitHub)
- Instaclustr: Postgres vs MongoDB: 10 Key Differences and How to Choose