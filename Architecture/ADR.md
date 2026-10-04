---
title: ADR
---
# Architecture Decision Records (ADR)

## Purpose
An Architecture Decision Record (ADR) captures an important architectural decision, the context in which it was made, and its consequences. ADRs help the team understand why certain choices were made and provide a historical record for future reference.

## Format
Each ADR follows the template below. ADRs are stored as individual pages under `Architecture/ADR`.

## Index of ADRs

| ID | Title | Status | Date |
|----|-------|--------|------|
| ADR-001 | Backend Language | Proposed | TBD |
| ADR-002 | Database | Proposed | TBD |
| ADR-003 | Authentication Provider | Proposed | TBD |
| ADR-004 | Messaging System | Proposed | TBD |
| ADR-005 | Backend Architecture | Proposed | TBD |
| ADR-006 | Testing Framework | Proposed | TBD |
| ADR-007 | Frontend Build Tool | Proposed | TBD |

## ADR Template

```markdown
# ADR-XXX: [Title]

## Status
[Proposed | Accepted | Rejected | Superseded by ADR-YYY]

## Date
YYYY-MM-DD

## Context
What is the issue that we are seeing that is motivating this decision or change?

## Decision
What is the change that we are actually proposing or have agreed to implement?

## Consequences
What becomes easier or more difficult to do because of this change?

## Alternatives Considered
What other options were evaluated?

## References
Links to spikes, PoCs, documentation, or other relevant material.
```

## Notes
- The status of each ADR must be updated as decisions are made.
- When an ADR is superseded, a new ADR must be created and the old one marked as superseded.
- All ADRs must be linked from the relevant spike documentation.