---
title: Definition-of-Done
---
# Definition of Done (DoD)

The Definition of Done is a shared understanding of what it means for a product increment to be complete.

The team has not yet formally defined the DoD. The following is a proposed starting point based on common agile practices. It will be reviewed, adapted, and approved by the team during Sprint 1 planning.

## Proposed Checklist

A user story or task is considered Done when:

- Code is written, reviewed, and merged into the appropriate branch.
- All acceptance criteria are met.
- Unit tests are written and pass.
- Integration tests are written and pass (if applicable).
- Code follows the team's style guidelines (ESLint, Prettier).
- No critical or high-severity bugs are present.
- Documentation is updated (API documentation, Wiki, code comments).
- The feature is deployed to the staging environment and verified.
- The Product Owner accepts the story.
- The story is moved to the Done column on the Kanban board.

## Additional Criteria for the Project

Given the project constraints, the following may also be required:

- The API contract (OpenAPI) is updated if endpoints change.
- Security considerations (OWASP API Security Top 10) are addressed.
- Performance impact is assessed if relevant.
- The feature works on the target browsers and devices (responsive design).

## Status
Not yet approved. To be defined in Sprint 1 planning.