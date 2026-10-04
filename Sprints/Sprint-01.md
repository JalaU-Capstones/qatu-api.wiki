---
title: Sprint-01
---
# Sprint 01

## Status
Planned. The sprint backlog will be finalized during Sprint Planning on 2026-10-06.

## Sprint Details

| Field | Value |
|-------|-------|
| Sprint Number | 1 |
| Start Date | 2026-10-06 |
| End Date | 2026-10-13 |
| Duration | 1 week |
| Scrum Master | Alejandro Botina (@CodeWithBotinaOficial) |
| Tech Lead | Alejandro Botina (@CodeWithBotinaOficial) |
| Product Owner | Juan Esteves (@juan.esteves.jalauniversity) |

## Sprint Goal
Set up the project foundation and deliver the first vertical slice of authentication and security.

## Sprint Backlog

The following user stories are proposed for Sprint 1. Final selection will be confirmed during Sprint Planning on 2026-10-06, taking into account team capacity and priorities.

| Story ID | Title | Estimate (SP) | Owner | Status |
|----------|-------|---------------|-------|--------|
| US-01 | Buyer Registration | 3 | TBD | To Do |
| US-02 | Buyer Login | 2 | TBD | To Do |
| US-24 | Input Validation | 5 | TBD | To Do |
| US-25 | Row Level Security Policies | 8 | TBD | To Do |
| US-29 | CI/CD Pipeline | 5 | TBD | To Do |
| US-30 | Automated Migrations | 3 | TBD | To Do |

**Total Proposed:** 26 SP

**Note:** The team's estimated capacity for Sprint 1 is 13-18 SP due to setup overhead and learning curve. The final sprint backlog will be a subset of the above, prioritized as follows:

1. US-01: Buyer Registration (3 SP)
2. US-02: Buyer Login (2 SP)
3. US-29: CI/CD Pipeline (5 SP)
4. US-30: Automated Migrations (3 SP)
5. US-24: Input Validation (5 SP)
6. US-25: Row Level Security Policies (8 SP)

The team may defer US-24 and US-25 to Sprint 2 if capacity is insufficient.

## Ceremonies

| Ceremony | Date | Time | Location | Notes |
|----------|------|------|----------|-------|
| Sprint Planning | 2026-10-06 | 85 min (in class) | Microsoft Teams | Includes planning, review, retrospective, daily |
| Daily Scrum | 2026-10-07 | 15 min | Microsoft Teams | |
| Daily Scrum | 2026-10-08 | 15 min | Microsoft Teams | |
| Daily Scrum | 2026-10-09 | 15 min | Microsoft Teams | |
| Daily Scrum | 2026-10-12 | 15 min | Microsoft Teams | |
| Sprint Review | 2026-10-13 | 20 min | Microsoft Teams | Demo to Product Owner |
| Sprint Retrospective | 2026-10-13 | 20 min | Microsoft Teams | Start-Stop-Continue |

## Definition of Ready and Definition of Done

The team will review and approve the Definition of Ready and Definition of Done during Sprint Planning. Draft versions are available in the Wiki:
- [Definition of Ready](Project/Definition-of-Ready)
- [Definition of Done](Project/Definition-of-Done)

## Risks and Impediments

| Risk | Mitigation | Status |
|------|------------|--------|
| Team inexperience with the stack | Pair programming, knowledge sharing, spikes completed | Open |
| Short sprint duration (1 week) | Focus on a small, achievable sprint goal | Open |
| CI/CD pipeline setup may take longer than expected | Prioritize a minimal pipeline first (lint + test) | Open |
| Supabase and RabbitMQ integration complexity | Use Testcontainers for integration tests, document patterns | Open |

## Notes
- The first sprint is the shortest and most uncertain. The team will focus on establishing a solid foundation rather than delivering many features.
- The Scrum Master and Tech Lead for Sprint 1 is Alejandro Botina. Rotation begins in Sprint 2.
- All team members are expected to attend daily scrums and contribute to the sprint backlog.
- The Sprint Review will be attended by the Product Owner (practitioner).

## References
- [Product Backlog](Artifacts/Product-Backlog)
- [User Stories](Artifacts/User-Stories)
- [Epics](Artifacts/Epics)
- [Definition of Ready](Project/Definition-of-Ready)
- [Definition of Done](Project/Definition-of-Done)
- [Sprint 1 Planning Notes](Artifacts/Meeting-Notes/Sprint-01-Planning)
- [Sprint 1 Retrospective](Artifacts/Retrospectives/Sprint-01-Retrospective)