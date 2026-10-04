---
title: Definition-of-Done
---
# Definition of Done (DoD)
**Status: Approved**  
**Date: 2026-10-04**  
**Team: Grupo 2 — Qatu Marketplace**

## Purpose
The Definition of Done establishes a shared standard for what it means to complete a user story, task, or feature increment. Consistent application ensures quality, transparency, and release readiness.

## Done Checklist
A user story or task is considered Done when:
- Code is written, reviewed by at least one peer, and merged into the target branch.
- All acceptance criteria are fully met and verified.
- Unit tests are written and pass successfully.
- Integration tests are written and pass where applicable.
- Code complies with team style standards: ESLint reports zero errors; Prettier formatting is applied.
- No critical or high-severity bugs remain open for the feature.
- Relevant documentation is updated: API documentation, project Wiki, and code comments.
- The feature is deployed to the staging environment and verified functional.
- The Product Owner accepts and signs off on the story.
- The story is moved to the Done column on the GitLab Kanban board.

## Additional Project Criteria
The following also apply as required:
- If endpoints change, the OpenAPI specification is updated to match.
- Security considerations aligned with OWASP API Security Top 10 are reviewed and addressed.
- Performance impact is assessed and documented where relevant.
- Frontend deliverables meet responsive design requirements across target browsers and devices.

## Notes
- This definition is effective from Sprint 1 onward.
- All team members are responsible for verifying these conditions before marking work complete.
- This definition may be refined in retrospectives based on team experience and project needs.