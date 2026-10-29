---
title: Meeting-Notes
---
# Meeting Notes

## Status
Template approved by the team on 2026-10-04. Notes will be added after each ceremony.

## Purpose
This page centralizes the notes from all team meetings, including Sprint Planning, Daily Scrums, Sprint Review, and Sprint Retrospective. Meeting notes ensure that decisions, blockers, and action items are documented and accessible to all team members.

## Meeting Types

| Meeting | Frequency | Duration | Participants |
|---------|-----------|----------|--------------|
| Sprint Planning | Weekly (Tuesday) | 30 min | All team members |
| Daily Scrum | Monday to Friday | 15 min | All team members |
| Sprint Review | Weekly (Tuesday) | 20 min | All team members, Product Owner |
| Sprint Retrospective | Weekly (Tuesday) | 20 min | All team members |

## Note-Taking Responsibility
The Scrum Master for the current sprint is responsible for documenting the notes and adding them to this page. If the Scrum Master is absent, another team member is assigned during the meeting.

## Template

```markdown
# [Meeting Type] - Sprint [Number]

**Date:** YYYY-MM-DD
**Time:** HH:MM - HH:MM
**Location:** Microsoft Teams
**Participants:** [List of attendees]
**Absent:** [List of absent members]

## Agenda
1. [Agenda item 1]
2. [Agenda item 2]
3. [Agenda item 3]

## Discussion
[Summary of the discussion, key points raised, different perspectives.]

## Decisions
- [Decision 1]
- [Decision 2]

## Action Items

| Action | Owner | Due Date | Status |
|--------|-------|----------|--------|
| [Action 1] | [Name] | YYYY-MM-DD | Open |
| [Action 2] | [Name] | YYYY-MM-DD | Open |

## Blockers
- [Blocker 1]
- [Blocker 2]

## Next Meeting
[Date and time of next meeting]
```

## Index of Meeting Notes

| Sprint | Meeting | Date | Link |
|--------|---------|------|------|
| Sprint 1 | Planning | 2026-10-06 | [Sprint-01-Planning](Artifacts/Meeting-Notes/Sprint-01-Planning) |
| Sprint 1 | Daily Scrum | 2026-10-07 | [Sprint-01-Daily-2026-10-07](Artifacts/Meeting-Notes/Sprint-01-Daily-2026-10-07) |
| Sprint 1 | Daily Scrum | 2026-10-08 | [Sprint-01-Daily-2026-10-08](Artifacts/Meeting-Notes/Sprint-01-Daily-2026-10-08) |
| Sprint 1 | Daily Scrum | 2026-10-09 | [Sprint-01-Daily-2026-10-09](Artifacts/Meeting-Notes/Sprint-01-Daily-2026-10-09) |
| Sprint 1 | Daily Scrum | 2026-10-12 | [Sprint-01-Daily-2026-10-12](Artifacts/Meeting-Notes/Sprint-01-Daily-2026-10-12) |
| Sprint 1 | Review | 2026-10-13 | [Sprint-01-Review](Artifacts/Meeting-Notes/Sprint-01-Review) |
| Sprint 1 | Retrospective | 2026-10-13 | [Sprint-01-Retrospective](Artifacts/Meeting-Notes/Sprint-01-Retrospective) |

*Note: Subpages will be created as meetings occur. The Scrum Master is responsible for creating and updating them.*

## Sprint 1 Planning - Draft Notes

**Date:** 2026-10-06 (planned)  
**Status:** Pre-planning decisions already made asynchronously. Final sprint backlog to be confirmed during the planning meeting.

### Pre-Sprint Decisions (Completed)
- Spikes SP-01 to SP-07 completed and documented.
- ADR-001 to ADR-007 accepted.
- Product Backlog created with 14 Epics and 34 User Stories.
- Definition of Ready and Definition of Done drafted (to be approved in planning).
- Working agreements and communication channels defined.
- GitLab repositories created (api, client).
- Wiki structure defined.

### Proposed Sprint Goal
Set up the project foundation and deliver the first vertical slice of authentication and security.

### Proposed Sprint Backlog

| Story ID | Title | Estimate (SP) | Owner |
|----------|-------|---------------|-------|
| US-01 | Buyer Registration | 3 | @Leotopo  |
| US-02 | Buyer Login | 2 | @agusmounier  |
| US-24 | Input Validation | 5 | @Gadrilee  |
| US-25 | Row Level Security Policies | 8 | @Gadrilee  |
| US-29 | CI/CD Pipeline | 5 | @CodeWithBotinaOficial, @Gadrilee |
| US-30 | Automated Migrations | 3 | @CodeWithBotinaOficial |

**Total Proposed:** 26 SP

### Capacity Check
- Team size: 4 members
- Available hours per member per week: ~12 hours (part-time, academic workload)
- Total available hours: ~48 hours
- Estimated velocity for Sprint 1: 13-18 SP (due to setup overhead and learning curve)
- The proposed backlog exceeds estimated capacity. The team will select a subset during planning.

### Planned Ceremonies for Sprint 1
- Planning: 2026-10-06, 85 minutes (including review, retrospective, daily)
- Daily Scrums: 2026-10-07 to 2026-10-12, 15 minutes each
- Review: 2026-10-13, 20 minutes
- Retrospective: 2026-10-13, 20 minutes