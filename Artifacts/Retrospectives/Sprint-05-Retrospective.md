---
title: Sprint-05-Retrospective
---
# Sprint 05 Retrospective

## Sprint Details

| Field | Value |
|-------|-------|
| Sprint Number | 5 |
| Date of ceremony | 2026-11-11 |
| Facilitator | Alejandro Botina (@CodeWithBotinaOficial) |
| Participants | All team members + Product Owner |
| Format | Padlet (asynchronous) + team interaction |
| Padlet | [Retrospective Sprint 5](https://padlet.com/alejandrobotina0125/retrospective-sprint-5-s025bcmawc754gp3hzm0) |
| Board image | `Sprint-05-Retrospective.png` |

## Ceremony Recording

[Sprint 5 Review + Retrospective Recording](https://jalauniv-my.sharepoint.com/:v:/r/personal/alejandro_botina0125_jala_edu/Documents/Grabaciones/Sprint%20Ceremonies-20261111_121959-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4?d=wa92fef122e8c4cb3a07498bcebdfc303&csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcGFkIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsVmlldyI6IlNoYXJlRGlyZWN0b3J5In19&e=EvdTnd)

## Retrospective Board

![Sprint 5 Retrospective board](Sprint-05-Retrospective.png)

## What went well

**Auth refactor (US-35) landed cleanly** — Alejandro Botina Herrera

> Replacing Bearer tokens with HttpOnly cookies plus CSRF protection was a foundational security change. It touched both backend and frontend, yet integrated smoothly without blocking dependent features. Every authenticated flow now uses the new session pattern consistently.

**Good advance** — Agus Mounier

> As in the last weeks, the team has successfully advanced in the project.

**Solid sprint delivery** — Gabriel Mamani Sandoval

> We delivered key features (cookie auth, cart, checkout) with real integration tests, and code reviews caught issues before merge.

## What should be improved

**Strengthen Decisions Through Spikes and ADRs** — Alejandro Botina Herrera

> In multiple instances, implementation details were decided during coding rather than agreed upon beforehand; this led to rework, misalignment between frontend and backend, and late adjustments.

## Action items

**Before Sprint 5 Planning** — Alejandro Botina Herrera

> Before any Sprint 5 planning, review the backlog and identify items that require a spike or ADR. Schedule these as pre-work so decisions are firm before stories are assigned.

## Notes

Sprint 5 retrospective captured in full. All items transcribed from the Padlet board.

## References

- [Padlet - Sprint 5](https://padlet.com/alejandrobotina0125/retrospective-sprint-5-s025bcmawc754gp3hzm0)
- [Sprint 5](Sprints/Sprint-05)
- [Sprint 6](Sprints/Sprint-06)
