---
title: ADR-001-Backend-Language
---
# ADR-001 — Backend Language

## Status
**Accepted** · 2026-10-03

## Context
The Qatu Marketplace Capstone project requires a backend programming language. The team has basic familiarity with both C# and JavaScript. The frontend will be built with **Vanilla JavaScript** (no frameworks). Sprints are 1 week long, with ~7 sprints total — speed of delivery and team cohesion are critical.

Two primary options were evaluated via Spike SP-01:
- C# with ASP.NET Core
- JavaScript with Node.js + Express.js

TypeScript was also considered as an optional enhancement but not required for the initial decision.

## Decision
**Use JavaScript running on Node.js, with Express.js as the web framework.**

### Rationale
| Factor | Why JavaScript/Express |
|---|---|
| **Shared language** | Frontend is Vanilla JS → full-stack consistency; no cross-language context switching |
| **Team preference** | Team explicitly prefers JavaScript; consensus accelerates delivery |
| **Speed of delivery** | Minimal boilerplate; rapid endpoint prototyping fits 1-week sprint cadence |
| **I/O-bound workload fit** | Node.js event model is ideal for API, database, and auth traffic patterns in a marketplace |
| **Ecosystem** | Express is mature, well-documented, and widely used; vast library support |
| **Tooling alignment** | ESLint, Prettier, pre-commit hooks work identically across frontend and backend |
| **Evolution path** | TypeScript can be adopted incrementally later without rewriting everything |

## Consequences

### Positive
- Single language across frontend and backend → shared knowledge, reduced duplication
- Lower learning curve → faster contribution from all team members
- Familiar patterns and tooling → consistent code style and quality
- Rapid iteration → working features delivered each sprint
- Express is recommended in course materials → aligned with academic guidance

### Tradeoffs & Mitigations
| Risk | Mitigation |
|---|---|
| No compile-time type checking | Enable strict ESLint rules; validate all incoming data; write comprehensive unit/integration tests |
| Runtime type errors | Centralize data validation schemas; use consistent object shapes; enforce code reviews |
| Future maintainability | Plan a technical debt review after Sprint 3; evaluate incremental TypeScript adoption then |
| Performance at scale | Node.js easily handles projected marketplace traffic; add caching and optimize DB queries as needed |

### Alternatives Rejected
- **C# / ASP.NET Core** — Higher learning curve; separate language from frontend; more ceremony slows delivery; not aligned with team preference
- **JavaScript without Express** — Reinventing routing/middleware; unnecessary work
- **TypeScript immediately** — Valuable but not required; introduces extra learning overhead during early sprints; can be added later

## Team
- Agustín Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## References
- Spike SP-01: Backend Language
- Qatu Marketplace — Project Definition (SD4 Course)
- GitLab Repo: api — https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api