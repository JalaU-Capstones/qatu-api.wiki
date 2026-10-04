---
title: SP-01-Backend-Language
---
# Spike SP-01: Backend Language

## Objective
Determine whether the Qatu Marketplace backend should be developed in C# or JavaScript/TypeScript, based on the team's skills, project constraints, and long-term maintainability.

## Timebox
Start: 22:40  
End: 22:45  
Duration: 5 Minutes

## Participants
- Agustin Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Options Considered
1. C# (.NET / ASP.NET Core)
2. JavaScript / TypeScript (Node.js with Express.js or similar)

## Investigation
The team has basic knowledge of both JavaScript and C#. TypeScript knowledge is not confirmed. The following criteria were used for comparison:

- Team familiarity and learning curve
- Static typing and compile-time error detection
- Performance characteristics for the expected workload
- Ecosystem and library availability for the required features
- Integration with the chosen database and authentication provider
- Long-term maintainability for a project of this scope

## Findings

| Criterion | C# | JavaScript / TypeScript |
|-----------|----|-------------------------|
| Team familiarity | Basic knowledge | Basic knowledge; TypeScript not confirmed |
| Type safety | Statically typed at compiler level; catches whole classes of errors at compile time | TypeScript adds static typing but erases types at runtime |
| Performance | High throughput for CPU-bound and I/O-bound workloads; strong for long-lived backend systems with complex business logic | Excellent for I/O-bound operations and concurrent network requests |
| Ecosystem | Mature ecosystem with ASP.NET Core, Entity Framework, and strong tooling | Large ecosystem with Express.js, many ORMs, and rapid iteration |
| Learning curve | Moderate; C# and TypeScript share syntax features like async/await | Lower if team already knows JavaScript |
| Maintainability | Strong for long-lived systems; compiler catches regressions | Good with TypeScript; requires discipline in JavaScript |

Performance benchmarks show that .NET (C#) and Node.js (JavaScript) are both capable of handling high-throughput APIs. C# often leads in raw throughput for CPU-bound workloads, while Node.js excels in I/O-bound scenarios. The practical difference depends on the workload profile of Qatu.

## Recommendation
Based on the team's current skills and the project's emphasis on rapid iteration within a short timeline, JavaScript/TypeScript with Node.js is recommended as the primary option, provided the team commits to using TypeScript for static typing. If the team prefers stronger compile-time guarantees and has the time to reinforce C# knowledge, C# with ASP.NET Core is a viable alternative.

This recommendation is preliminary and must be confirmed by the team during the spike session.

## Decision
TBD

## Date
October 3, 2026  

## References
- ADR-001: Backend Language