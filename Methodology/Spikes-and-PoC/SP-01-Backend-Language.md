---
title: SP-01-Backend-Language
---
# Spike SP-01 — Backend Language

## Objective
Determine whether the Qatu Marketplace backend should be developed in **C# (.NET / ASP.NET Core)** or **JavaScript / TypeScript (Node.js + Express.js)**, based on team skills, project constraints, timeline, and long-term maintainability.

## Timebox
- Start: 2026-10-03 22:40
- End: 2026-10-03 22:45
- Duration: 5 minutes

## Participants
- Agustín Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Options Considered
1. **C#** — .NET 8+ / ASP.NET Core
2. **JavaScript** — Node.js + Express.js (plain JavaScript, no TypeScript initially)
3. **TypeScript** — Node.js + Express.js with type safety (evaluated as a recommended enhancement)

## Context & Constraints
- Team: 4 members, 1-week sprints (Oct 6 – Nov 24, 2026), Scrumban methodology
- Frontend: Vanilla JavaScript (no frameworks) → unified language potential
- Timeline: ~7 sprints total; short cycles emphasize rapid iteration
- Tooling: ESLint, Prettier, pre-commit hooks; GitLab CI/CD; Jest or equivalent for testing
- Backend repo: `api` — https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api

## Comparison Criteria & Findings

| Criterion | C# (.NET) | JavaScript (Node.js + Express) |
|---|---|---|
| Team familiarity | Basic knowledge across the team | Basic knowledge across the team; frontend uses Vanilla JS → shared language |
| Type safety | Static at compile time; errors caught early; robust enforcement | Dynamic typing; runtime-only checks → higher risk of subtle type bugs; mitigated by strict linting & discipline |
| Performance | Excellent for CPU-bound logic; strong throughput; consistent for long-lived systems | Excellent for I/O-bound workloads (API, DB, auth); matches Qatu’s profile well; event-driven model fits marketplace traffic patterns |
| Ecosystem & tooling | Mature, cohesive stack: EF Core, built-in DI, auth, validation | Massive npm ecosystem; Express is minimal, widely documented; aligns with frontend tooling |
| Learning curve | Moderate–steep: new language + ecosystem + different paradigms | Lower: team already writes JavaScript for frontend; shared concepts reduce context switching |
| Maintainability | Excellent: compiler enforces contracts; refactors are safer | Good with strict discipline: ESLint, consistent conventions, code reviews; no compile-time type guard |
| Frontend–backend alignment | Separate languages; higher cognitive load; duplicated tooling setup | Single language across stack; shared linting, patterns, and knowledge; faster onboarding |
| Rapid iteration fit | More ceremony per change; slower prototyping | Minimal boilerplate; quick endpoint setup; aligns with 1-week sprint delivery pace |

## Recommendation
**Choose JavaScript with Node.js + Express.js as the primary backend language.**

### Rationale
- **Frontend alignment**: Your frontend is Vanilla JavaScript — using the same language removes a major context-switch penalty and enables shared knowledge across the full stack.
- **Timeline fit**: 1-week sprints demand fast delivery cycles. JavaScript + Express requires less boilerplate and lets you ship working endpoints faster.
- **Team preference**: The team already prefers JavaScript; starting with consensus improves morale and collaboration.
- **Risk mitigation**: TypeScript is valuable but not mandatory to start. You can adopt it incrementally once the core API is stable and the team is comfortable — the architecture should support gradual migration.
- **Compensating for lack of TypeScript**: Enforce strict linting (`eslint:recommended` + `prettier` + pre-commit hooks), comprehensive unit/integration tests, and clear data validation on all inputs to catch errors early.

## Decision
**DECIDED: JavaScript with Node.js + Express.js**

- Adopted: 2026-10-03
- Team consensus: All members agree
- Migration path: Evaluate TypeScript adoption after Sprint 3 or 4 as a quality improvement

## Consequences
- Unified language stack
- Faster iteration & lower learning curve
- Discipline required: linting, validation, tests compensate for lack of compile-time types
- Plan for possible TypeScript adoption later as a separate improvement
- Frontend patterns and tooling standards apply to backend too

## References
- ADR-001: Backend Language
- SD4 Course Materials — Qatu Marketplace Definition