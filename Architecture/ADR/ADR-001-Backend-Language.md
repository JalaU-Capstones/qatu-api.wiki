---
title: ADR-001-Backend-Language
---
# ADR-001: Backend Language

## Status
Proposed

## Date
October 3, 2026

## Context
The Qatu Marketplace project requires a backend language. The project constraints allow C# or JavaScript/TypeScript. The team has basic knowledge of both JavaScript and C#, but TypeScript experience is not confirmed. A spike (SP-01) was conducted to evaluate both options against criteria including team familiarity, type safety, performance, ecosystem, and maintainability.

## Decision
TBD. Based on the spike findings, JavaScript/TypeScript with Node.js is the preliminary recommendation, pending team confirmation.

## Consequences

### If JavaScript/TypeScript is chosen:
- The team can leverage existing JavaScript knowledge, reducing the learning curve.
- A unified language across frontend and backend is possible, which may simplify context switching.
- TypeScript must be adopted to compensate for JavaScript's lack of compile-time type safety.
- The team must reinforce TypeScript skills if they are not already confident.

### If C# is chosen:
- The team benefits from compile-time type safety and a mature ecosystem.
- The learning curve may be steeper for team members with limited C# experience.
- The backend language differs from the frontend, which may increase cognitive load.

## Alternatives Considered
- C# with ASP.NET Core
- JavaScript with Express.js (without TypeScript)
- TypeScript with Express.js

## References
- Spike SP-01: Backend Language