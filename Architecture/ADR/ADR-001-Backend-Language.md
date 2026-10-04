---
title: ADR-001-Backend-Language
---
# ADR-001: Backend Language

## Status
**Accepted** 

## Date
October 3, 2026

## Context
The Qatu Marketplace project requires a backend technology decision. Two viable options were identified: C# (.NET) and JavaScript/TypeScript (Node.js). The team has basic familiarity with both languages; TypeScript proficiency has not yet been confirmed. Spike SP-01 evaluated both options against team readiness, performance, ecosystem, and maintainability criteria.

## Decision
**Use TypeScript running on Node.js** as the primary backend language.

## Consequences

### Positive
- Leverages existing JavaScript knowledge — shorter learning curve, faster onboarding
- Unified language across frontend (Vue.js) and backend — reduced context switching, shared patterns
- Massive ecosystem — mature libraries for authentication, validation, ORM, and API development
- Aligns with the team’s full-stack capstone track — resources and guidance are readily available
- TypeScript provides static analysis and tooling support to catch errors early

### Tradeoffs & Mitigations
- TypeScript skills need reinforcement → **Mitigation:** Include TypeScript in the team’s definition-of-done; enable strict mode in `tsconfig.json`; schedule a 1-hour team sync on TypeScript best practices
- Type erasure at runtime → **Mitigation:** Implement data validation libraries (Zod, Joi) for runtime safety
- Discipline required for maintainability → **Mitigation:** Enforce ESLint + Prettier, code reviews, and consistent folder structure

## Alternatives Considered
| Alternative | Rationale for Rejection |
|---|---|
| **C# with ASP.NET Core** | Solid option, but introduces a second language/ecosystem; steeper learning timeline; diverges from frontend stack — slower delivery for a capstone with fixed deadlines |
| **JavaScript without TypeScript** | Rejected — insufficient type safety; technical debt risk is unacceptable for a maintainable production project |

## References
- Spike SP-01: Backend Language