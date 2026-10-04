---
title: SP-01-Backend-Language
---
# Spike SP-01: Backend Language

## Objective
Determine whether the Qatu Marketplace backend should be developed in C# or JavaScript/TypeScript, based on team skills, project constraints, and long-term maintainability.

## Timebox
- Start: 22:40
- End: 22:45
- Duration: 5 minutes

## Participants
- Agustín Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Options Considered
1. C# (.NET / ASP.NET Core)
2. JavaScript / TypeScript (Node.js with Express.js or equivalent)

## Investigation
The team has basic working knowledge of both JavaScript and C#. Confirmed proficiency in TypeScript has not yet been established. The following criteria guided the comparison:

- Team familiarity and learning curve
- Static typing and compile-time error detection
- Performance profile for the expected workload
- Ecosystem and library support for required features
- Integration with the selected database and authentication system
- Long-term maintainability for a production-grade marketplace

## Findings

| Criterion | C# (.NET) | JavaScript / TypeScript (Node.js) |
|---|---|---|
| Team Familiarity | Basic working knowledge confirmed | Basic knowledge confirmed; TypeScript proficiency unconfirmed |
| Type Safety | Native compile-time static typing — entire classes of errors caught before deployment | TypeScript adds static typing, but types are erased at runtime; requires strict discipline |
| Performance | Strong for CPU-bound and sustained workloads; predictable performance under heavy business logic | Excellent for I/O-bound operations, concurrent requests, and real-time traffic |
| Ecosystem | Mature, opinionated framework (ASP.NET Core); robust ORM (Entity Framework); unified tooling | Broad, flexible ecosystem; Express.js/NestJS; multiple ORM options; faster iteration velocity |
| Learning Curve | Moderate — concepts like async/await are familiar, but framework patterns differ | Lower — builds on existing JavaScript knowledge; TypeScript adds incremental learning |
| Maintainability | Excellent for long-lived systems; compiler enforces consistency | Very good with TypeScript; lightweight and familiar frontend/backend patterns |

> **Performance Note:** Benchmarks show both platforms easily support marketplace-scale traffic. C# typically leads in raw throughput for CPU-intensive tasks; Node.js excels at handling many concurrent connections and I/O-bound work — the dominant pattern in marketplaces (APIs, listings, user interactions).

## Recommendation
**Select JavaScript/TypeScript with Node.js**, under the condition that the team adopts TypeScript as the standard from day one. This choice minimizes the learning curve, unifies the tech stack with the frontend (Vue.js), and supports rapid delivery — critical for a capstone with a fixed timeline. C# remains a valid alternative if the team prefers stronger compile-time guarantees and is willing to invest additional time in upskilling.

## Decision
**JavaScript / TypeScript with Node.js** 

## Date
October 3, 2026

## References
- ADR-001: Backend Language