---
title: Sprint-04-Retrospective
---
# Sprint 04 Retrospective

## Sprint Details

| Field | Value |
|-------|-------|
| Sprint Number | 4 |
| Date | 2026-11-03 |
| Facilitator | Gabriel Mamani (@Gadrilee) |
| Format | Padlet Board (Asynchronous) + Team Interaction (Synchronous) |
| Board Link | [Padlet - Sprint 4 Retrospective](https://padlet.com/gadrielsandovalc/etrospective-sprint-4-qatu-s0254e6j0alxn206hiyk) |

## Ceremony Recording

[Sprint 4 Review + Retrospective Recording](https://jalauniv-my.sharepoint.com/:v:/r/personal/alejandro_botina0125_jala_edu/Documents/Grabaciones/Sprint%20Ceremonies-20261103_142311-Meeting%20Recording.mp4?d=w3802d728ce314ae5b911c43423773fad&csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Zg2tGc)

## Retrospective Board

![Sprint 4 Retrospective Board](./Sprint-04-Retrospective.png)

## Retrospective Board Summary

### 🟢 What Went Well (Continue Doing)

| Member | Insight |
|--------|---------|
| Agus Mounier | **Good advance.** As in the last weeks, the team has successfully advanced in the project. |
| Gabriel Mamani Sandoval | **Solid sprint delivery.** We delivered key features (cookie auth, cart, checkout) with real integration tests, and code reviews caught issues before merge. |
| Alejandro Botina Herrera | **Auth refactor (US-35) landed cleanly.** Replacing Bearer tokens with HttpOnly cookies plus CSRF protection was a foundational security change. It touched both backend and frontend, yet integrated smoothly without blocking dependent features. Every authenticated flow now uses the new session pattern consistently. |

### 🔴 What Should Be Improved (Stop or Change)

| Member | Insight |
|--------|---------|
| Alejandro Botina Herrera | **Strengthen Decisions Through Spikes and ADRs.** In multiple instances, implementation details were decided during coding rather than agreed upon beforehand; this led to rework, misalignment between frontend and backend, and late adjustments. |

### 🔵 Action Items (Start Doing)

| Action Item | Owner | Context |
|-------------|-------|---------|
| Before Sprint 5 Planning | Not specified (posted by Alejandro Botina Herrera) | Before any Sprint 5 planning, review the backlog and identify items that require a spike or ADR. Schedule these as pre-work so decisions are firm before stories are assigned. |

## Team Interaction & Consensus

Synthesized from the board:

- The team reported continued progress and a solid sprint delivery.
- The US-35 authentication refactor was described as a foundational security change that integrated across backend and frontend without blocking dependent features.
- The board identified implementation decisions made during coding as a source of rework, frontend/backend misalignment, and late adjustments.
- The proposed team-level action was to identify spike or ADR needs during backlog review and schedule that work before assigning stories.
- The board does not mention visual integration or mockup alignment.

## Next Steps

- Inferred: Carry US-12, US-13, US-14, and US-15 into Sprint 6 to complete the remaining seller workflow and orders work.
- Inferred: Apply the board's planning lesson by surfacing decisions that need a spike or ADR before assigning Sprint 6 stories.
- Inferred: Scrum Master and Tech Lead responsibilities rotate to Agustín Mounier for Sprint 6.

## References

- [Sprint 3](Sprints/Sprint-03)
- [Sprint 4](Sprints/Sprint-04)
- [Sprint 5](Sprints/Sprint-05)
- [Sprint 6](Sprints/Sprint-06)
- [Padlet Board - Sprint 4](https://padlet.com/gadrielsandovalc/etrospective-sprint-4-qatu-s0254e6j0alxn206hiyk)
- [Sprint 3 Retrospective](Sprint-03-Retrospective)
