---
title: SP-05-Backend-Architecture
---
# Spike SP-05: Backend Architecture

## Objective
Determine which backend architecture pattern the Qatu Marketplace API should use, based on team experience, project constraints, testability, maintainability, and alignment with the chosen technology stack (JavaScript, Node.js, Express.js, PostgreSQL, Sequelize, Supabase Auth, RabbitMQ).

## Timebox
Start: 2026-10-03 23:20  
End: 2026-10-03 23:45  
Duration: 25 minutes  

## Participants
- Agustin Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Options Considered
1. Onion Architecture
2. Clean Architecture
3. Hexagonal Architecture (Ports and Adapters)
4. Layered Architecture (traditional 3-tier)

## Investigation
The project allows a free choice of backend architecture. The team has previous experience with Onion Architecture across multiple academic projects. The following criteria were used for comparison:

- Team familiarity and learning curve
- Separation of concerns and testability
- Independence from frameworks and databases
- Alignment with the chosen stack (Node.js, Express.js, Sequelize, RabbitMQ)
- Suitability for a short, intensive project with weekly sprints
- Support for dependency inversion and domain-driven design

## Findings

| Criterion | Onion Architecture | Clean Architecture | Hexagonal Architecture | Layered Architecture |
|-----------|-------------------|-------------------|----------------------|---------------------|
| Team familiarity | High (all members have prior experience) | Low to moderate | Low | High |
| Learning curve | Low | Moderate to high | Moderate | Low |
| Separation of concerns | Strong (concentric layers) | Strong (concentric layers) | Strong (ports and adapters) | Moderate (horizontal layers) |
| Testability | High | High | High | Moderate |
| Framework independence | High (domain at center) | High (domain at center) | High (domain at center) | Low (framework often at top) |
| Database independence | High (repository interfaces) | High (repository interfaces) | High (ports for persistence) | Low (data access layer often tied to ORM) |
| Alignment with Express.js | Moderate to high (controllers as adapters) | Moderate to high (controllers as adapters) | High (adapters for HTTP) | High (controllers in presentation layer) |
| Alignment with Sequelize | High (repositories abstract Sequelize models) | High (repositories abstract Sequelize models) | High (adapters for persistence) | Moderate (models and ORM often leak into business logic) |
| Alignment with RabbitMQ | High (messaging as infrastructure concern) | High (messaging as infrastructure concern) | High (messaging as adapter) | Moderate (messaging often coupled to business logic) |
| Suitability for weekly sprints | High (team can start quickly without ramp-up) | Moderate (ramp-up time required) | Moderate (ramp-up time required) | High |

### Architectural Concepts

**Onion Architecture** organizes code in concentric layers with the domain model at the center. Dependencies point inward. The domain layer has no dependencies on infrastructure, application services orchestrate use cases, and infrastructure (database, messaging, web) is at the outer layer. This is functionally equivalent to Clean Architecture in its dependency rule; the difference is mainly terminology and the number of layers.

**Clean Architecture** places entities and use cases at the center, with interface adapters and frameworks at the outer layers. It is conceptually similar to Onion Architecture, with slightly more explicit naming for use cases and boundaries.

**Hexagonal Architecture** (Ports and Adapters) places the application at the center with ports (interfaces) defining how the application interacts with the outside world, and adapters implementing those ports for specific technologies (HTTP, PostgreSQL, RabbitMQ).

**Layered Architecture** (traditional 3-tier) separates presentation, business logic, and data access into horizontal layers. It is simple but often leads to tight coupling between layers and framework leakage into business logic.

### Key Observations

1. **Onion Architecture is functionally equivalent to Clean Architecture for this project.** The dependency rule (dependencies point inward toward the domain) is the same. The team's prior experience with Onion Architecture means they can start Sprint 1 without a learning curve.

2. **Hexagonal Architecture offers strong alignment with Express.js and Sequelize** through ports and adapters. However, the team has no prior experience with it, and the conceptual overhead is not justified for a short project when Onion already provides the same benefits.

3. **Layered Architecture is the simplest but the weakest fit** for the project's emphasis on clean separation, testability, and framework independence. It would risk leaking Sequelize models into business logic.

4. **Onion Architecture supports all project requirements:** the domain layer holds business rules, application services orchestrate use cases, repositories abstract Sequelize, and RabbitMQ is treated as an infrastructure concern.

5. **For a short project with weekly sprints, team familiarity is a decisive factor.** Onion Architecture allows the team to focus on delivering features rather than learning a new architectural pattern.

## Recommendation
Onion Architecture is recommended as the backend architecture for Qatu Marketplace. This recommendation is based on the following:

- All team members have prior experience with Onion Architecture, eliminating learning curve risk in a short project.
- Onion Architecture is functionally equivalent to Clean Architecture in its dependency rule, providing the same benefits of testability, separation of concerns, and framework independence.
- It aligns cleanly with Express.js (controllers as outer-layer adapters), Sequelize (repositories abstracting models), and RabbitMQ (infrastructure concern).
- It supports dependency inversion, allowing the domain and application layers to be tested in isolation from infrastructure.
- It is sufficient for the project scope without the additional conceptual overhead of Hexagonal Architecture.

## Decision
Accepted. The team agrees to use Onion Architecture for the Qatu Marketplace backend.

## Date
2026-10-03

## References
- ADR-005: Backend Architecture
- Palermo, J. (2008). The Onion Architecture
- Martin, R. C. (2012). The Clean Architecture
- Cockburn, A. (2005). Hexagonal Architecture (Ports and Adapters)