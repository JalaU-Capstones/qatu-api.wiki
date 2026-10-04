---
title: ADR-005-Backend-Architecture
---
# ADR-005: Backend Architecture

## Status
Accepted

## Date
2026-10-03

## Context
The Qatu Marketplace project requires a backend architecture for the API. The project allows a free choice of architecture. The team evaluated Onion Architecture, Clean Architecture, Hexagonal Architecture, and traditional Layered Architecture. The team has prior experience with Onion Architecture across multiple academic projects. The chosen technology stack is JavaScript with Node.js and Express.js, PostgreSQL with Sequelize, Supabase Auth, and RabbitMQ. A spike (SP-05) was conducted to evaluate the options against criteria including team familiarity, learning curve, separation of concerns, testability, framework independence, and alignment with the chosen stack.

## Decision
The team adopts Onion Architecture for the Qatu Marketplace backend. The architecture will be organized in the following layers:

- Domain Layer: Entities, value objects, domain services, and repository interfaces. No dependencies on outer layers or infrastructure.
- Application Layer: Use cases and application services that orchestrate domain logic. Depends only on the domain layer.
- Infrastructure Layer: Implementations of repository interfaces (Sequelize), messaging adapters (RabbitMQ), authentication integration (Supabase), and other external concerns.
- Presentation Layer: Express.js controllers, routes, and middleware. Depends on the application layer through interfaces.

Dependencies point inward. The domain and application layers do not depend on Express.js, Sequelize, RabbitMQ, or Supabase.

## Consequences

### Positive
- The team can start Sprint 1 immediately without a learning curve, as all members have prior experience with Onion Architecture.
- The domain and application layers can be tested in isolation without a database, HTTP server, or message broker.
- Sequelize models are confined to the infrastructure layer, preventing ORM leakage into business logic.
- RabbitMQ is treated as an infrastructure concern, keeping messaging details out of the domain.
- Supabase Auth integration is handled at the infrastructure layer, with the domain only aware of user identity abstractions.
- The architecture supports dependency inversion, making it possible to replace infrastructure components without changing the domain.

### Negative
- More boilerplate than a traditional layered architecture, as each layer requires interfaces and mappings.
- Requires discipline to prevent infrastructure concerns from leaking into inner layers.
- Developers unfamiliar with dependency inversion may need guidance from the Tech Lead.

### Neutral
- Onion Architecture is functionally equivalent to Clean Architecture for the purposes of this project. The dependency rule and layer separation are the same.
- Hexagonal Architecture would provide similar benefits with a different vocabulary (ports and adapters). It was not chosen because the team has no prior experience with it and the conceptual overhead is not justified for this project.

## Alternatives Considered
- Clean Architecture: Functionally equivalent to Onion Architecture, but with different terminology. Not chosen because the team has no prior experience, and Onion provides the same benefits.
- Hexagonal Architecture: Strong alignment with Express.js and Sequelize through ports and adapters. Not chosen due to lack of team experience and additional conceptual overhead.
- Layered Architecture: Simple but weak on framework independence and testability. Not chosen because it risks leaking Sequelize models into business logic.

## References
- Spike SP-05: Backend Architecture
- Palermo, J. (2008). The Onion Architecture
- Martin, R. C. (2012). The Clean Architecture
- Cockburn, A. (2005). Hexagonal Architecture (Ports and Adapters)