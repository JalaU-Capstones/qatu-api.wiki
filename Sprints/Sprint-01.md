---
title: Sprint-01
---
# Sprint 01

## Status
Ready for Sprint Planning. Final backlog confirmation will occur during the Sprint Planning ceremony on 2026-10-06.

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
| Ceremony Location | Microsoft Teams |
| Board | Qatu - Kanban (subgroup level) |

## Sprint Goal

Set up the project foundation and deliver the first vertical slice of authentication.

By the end of Sprint 1, the team will have:
- A working backend API scaffold with Onion Architecture, linting, and testing setup.
- A working frontend SPA scaffold with Vite, MVVM structure, and linting.
- Supabase Auth integrated for buyer registration and login.
- A minimal CI/CD pipeline running lint and tests on merge requests.
- Automated database migrations for the initial schema.
- The first end-to-end flow: a visitor can register and log in.

## Capacity Planning

### Team Availability

| Member | Role | Available Hours (Sprint 1) | Notes |
|--------|------|----------------------------|-------|
| Alejandro Botina | Scrum Master, Tech Lead, Developer | ~10 hours | Also responsible for ceremonies and Wiki setup |
| Agustin Mounier | Developer | ~10 hours | |
| Leonardo Pitre | Developer | ~10 hours | |
| Gabriel Mamani | Developer | ~10 hours | |
| **Total** | | **~40 hours** | Reduced due to setup overhead and learning curve |

### Estimation Method

- Story Points are estimated using a modified Fibonacci scale (1, 2, 3, 5, 8, 13).
- The team's initial velocity assumption for Sprint 1 is **13 to 18 SP**.
- This range accounts for:
  - Project scaffolding and environment setup.
  - Learning curve for Supabase Auth, Sequelize migrations, and CI/CD.
  - Part-time availability (academic workload).
  - Ceremony time within the 85-minute weekly slot.

### Velocity Baseline

Sprint 1 establishes the baseline velocity for subsequent sprints. Actual velocity will be calculated at the end of the sprint and used for Sprint 2 planning.

## Sprint Backlog

The following User Stories are the **committed** Sprint 1 backlog. Selection is based on priority, dependencies, and capacity. Final commitment is confirmed during Sprint Planning.

| Story ID | Title | Estimate (SP) | Owner | Status | Priority |
|----------|-------|---------------|-------|--------|----------|
| US-01 | Buyer Registration | 3 | @Leotopo  | Done | Must |
| US-02 | Buyer Login | 2 | @agusmounier  | Done | Must |
| US-29 | CI/CD Pipeline | 5 | @Gadrilee  | Done | Must |
| US-30 | Automated Migrations | 3 | @CodeWithBotinaOficial  | Done | Must |
| **Total Committed** | | **13 SP** | | | |

### Stretch Stories

If capacity permits, the following stories may be pulled into Sprint 1 during the sprint:

| Story ID | Title | Estimate (SP) | Priority | Notes |
|----------|-------|---------------|----------|-------|
| US-24 | Input Validation | 5 | Must | Pull only if committed stories are complete and passing DoD |
| US-25 | Row Level Security Policies | 8 | Must | Recommended for Sprint 2 instead |

**Deferred to Sprint 2:**
- US-24: Input Validation (if not pulled in as stretch)
- US-25: Row Level Security Policies

### Story Dependencies

```mermaid
graph LR
    US29[US-29: CI/CD Pipeline] --> US01[US-01: Buyer Registration]
    US29 --> US02[US-02: Buyer Login]
    US30[US-30: Automated Migrations] --> US01
    US30 --> US02
    US01 --> US24[US-24: Input Validation]
    US02 --> US24
    US01 --> US25[US-25: RLS Policies]
    US02 --> US25
```

- US-29 (CI/CD) and US-30 (Migrations) unblock all subsequent work.
- US-01 and US-02 can be developed in parallel once the scaffold and migrations are in place.
- US-24 and US-25 depend on US-01 and US-02 being partially delivered.

### Technical Tasks (Not Counted in Velocity)

The following setup tasks must be completed but are not counted as story points. They are tracked as Issues with `type::task`:

| Task ID | Title | Estimate (hours) | Owner |
|---------|-------|------------------|-------|
| T-01 | Scaffold API repository (Onion Architecture folders, ESLint, Prettier, Vitest) | 2 | @CodeWithBotinaOficial |
| T-02 | Scaffold client repository (Vite, MVVM folders, ESLint, Prettier, Jasmine) | 2 | @CodeWithBotinaOficial |
| T-03 | Configure Supabase projects (dev, staging) and JWT secret | 1 | @CodeWithBotinaOficial |
| T-04 | Configure GitLab CI/CD variables and protected branches | 1 | @CodeWithBotinaOficial |
| T-05 | Create initial Wiki structure and pages | 2 | @CodeWithBotinaOficial |
| T-06 | Configure GitLab labels, milestones, epics, and boards | 2 | @CodeWithBotinaOficial |

These tasks are created as Issues in the appropriate repository with the `type::task` label and linked to the relevant epic.

## Definition of Ready and Definition of Done

The team will formally approve the Definition of Ready (DoR) and Definition of Done (DoD) at the start of Sprint Planning. The drafts are available at:

- [Definition of Ready](Project/Definition-of-Ready)
- [Definition of Done](Project/Definition-of-Done)

### DoR Checklist Applied to Sprint 1 Stories

| Story | DoR Met? | Notes |
|-------|----------|-------|
| US-01 | Yes | Narrative, acceptance criteria, estimate, priority documented. |
| US-02 | Yes | Narrative, acceptance criteria, estimate, priority documented. |
| US-29 | Yes | Narrative, acceptance criteria, estimate, priority documented. |
| US-30 | Yes | Narrative, acceptance criteria, estimate, priority documented. |

### DoD Applied to Sprint 1

Every Sprint 1 story must meet the following to be considered Done:
- Code written, reviewed, and merged.
- Unit tests pass with coverage targets.
- Integration tests pass where applicable.
- Acceptance criteria verified.
- API documentation (OpenAPI) updated.
- Wiki updated if architectural decisions changed.
- No critical or high-severity bugs.

## Ceremonies

### Sprint Planning - 2026-10-06

| Field | Value |
|-------|-------|
| Date | 2026-10-06 |
| Time | Within the 85-minute laboratory slot (after the 45-minute concept review) |
| Duration | 85 minutes total for planning, review, retrospective, and daily |
| Location | Microsoft Teams |
| Facilitator | Alejandro Botina |
| Participants | All members + Product Owner (practitioner) |

### Daily Scrums

| Date | Time | Duration | Location |
|------|------|----------|----------|
| 2026-10-07 | 09:45 | 15 min | Microsoft Teams |
| 2026-10-08 | 08:45 | 15 min | Microsoft Teams |
| 2026-10-09 | 14:40 | 15 min | Microsoft Teams |
| 2026-10-12 | TBD | 15 min | Microsoft Teams |

**Note:** Daily Scrums are held Monday to Friday. Since Sprint 1 starts on Tuesday, the first Daily is Wednesday. There is no Daily on Saturday or Sunday.

### Sprint Review - 2026-10-13

| Field | Value |
|-------|-------|
| Date | 2026-10-13 |
| Duration | 20 minutes |
| Location | Microsoft Teams |
| Participants | All members + Product Owner |
| Format | Demo of completed stories to the Product Owner |

### Sprint Retrospective - 2026-10-13

| Field | Value |
|-------|-------|
| Date | 2026-10-13 |
| Duration | 20 minutes |
| Location | Microsoft Teams |
| Facilitator | Alejandro Botina |
| Format | Start-Stop-Continue |

## Sprint Planning Agenda (85 minutes)

The Scrum Master follows this agenda during the 85-minute laboratory slot. The first 45 minutes are reserved for the practitioner's concept review.

| Time | Activity | Facilitator | Output |
|------|----------|-------------|--------|
| 00:00 - 00:15 | Sprint Planning: Review sprint goal, confirm capacity, review DoR and DoD | Scrum Master | Approved DoR and DoD |
| 00:15 - 00:30 | Sprint Planning: Confirm Sprint Backlog, assign owners, estimate remaining uncertainty | Scrum Master | Committed Sprint Backlog |
| 00:30 - 00:40 | Sprint Review (previous sprint is N/A for Sprint 1): Confirm no previous work | Scrum Master | N/A |
| 00:40 - 00:50 | Sprint Retrospective: Setup retrospective for Sprint 1 kickoff (Start-Stop-Continue baseline) | Scrum Master | Retrospective notes |
| 00:50 - 01:00 | Daily Scrum: First daily for Sprint 1 | Scrum Master | Daily notes |
| 01:00 - 01:25 | Overflow / open discussion / clarifications with Product Owner | Product Owner | Notes |

**Outputs to capture during the ceremony:**
- Confirmed Sprint Backlog with owners.
- DoR and DoD approved and moved from draft to approved.
- Sprint 1 baseline retrospective notes.
- First Daily Scrum notes.
- Action items documented in `Artifacts/Meeting-Notes/Sprint-01-Planning`.

## Sprint Risk and Impediments

| Risk | Likelihood | Impact | Mitigation | Status |
|------|------------|--------|------------|--------|
| Team inexperience with Supabase Auth | Medium | High | Spike SP-03 completed. Pair programming. Documentation. | Open |
| CI/CD pipeline setup may take longer than expected | Medium | Medium | Prioritize minimal pipeline first (lint + test). Add stages incrementally. | Open |
| Short sprint duration (1 week) | High | Medium | Limit sprint goal to foundation and first vertical slice. | Open |
| Sequelize migrations complexity | Low | Medium | Spike SP-02 completed. Use versioned migrations. Test in staging. | Open |
| Learning curve for Vitest and Testcontainers | Medium | Medium | Spike SP-06 completed. Pair programming. | Open |
| Team member availability during the week | Medium | Medium | Cross-training. Document decisions. Flexible task assignment. | Open |
| Wiki and GitLab setup overhead | Medium | Low | Setup tasks tracked separately. Scrum Master leads. | Open |

## Preparation Checklist for the Scrum Master (2026-10-05)

This checklist ensures everything is ready before Sprint Planning.

### Before the Ceremony

- [x] Verify all 14 Epics are created at the subgroup level.
- [x] Verify all 9 Milestones are created at the subgroup level (Sprint 1 to Sprint 7, Midterm Release, Final Release).
- [x] Verify all labels are created at the subgroup level (see `Methodology/Labels`).
- [x] Verify the Qatu - Kanban Issue Board is created with `status::` scopes.
- [x] Verify the Qatu - Epic Roadmap and Qatu - Epic Health Epic Boards are created.
- [x] Create US-01, US-02, US-29, US-30 as Issues in the API repository.
- [x] Create US-01 and US-02 as linked references in the Client repository (child tasks or linked issues).
- [x] Create T-01 to T-06 as Issues with `type::task` labels.
- [x] Assign each Issue to the EP-01, EP-12, or EP-09 Epic as appropriate.
- [x] Do not assign Milestone or Assignee yet; that is done during planning.
- [x] Prepare the DoR and DoD drafts to present during the ceremony.
- [x] Prepare the Sprint 1 Planning notes page in the Wiki.
- [x] Open the Sprint 1 page in the Wiki for reference during the ceremony.

### During the Ceremony

- [x] Facilitate Sprint Planning following the agenda above.
- [x] Confirm Sprint Backlog and assign owners.
- [x] Obtain Product Owner approval of the DoR and DoD.
- [x] Record decisions, action items, and blockers in the Planning notes.
- [x] Assign Milestones and Assignees to the committed Issues in GitLab.
- [x] Confirm the Qatu - Kanban board reflects the committed Sprint Backlog.

### After the Ceremony

- [x] Publish Sprint 1 Planning notes in the Wiki.
- [x] Update the Sprint 1 page with the confirmed backlog and owners.
- [x] Send a summary to the team via Microsoft Teams.
- [x] Ensure the first Daily Scrum is scheduled for 2026-10-07.

## Notes

- Sprint 1 is the shortest and most uncertain sprint. The team focuses on establishing a solid foundation rather than delivering many features.
- The Scrum Master and Tech Lead for Sprint 1 is Alejandro Botina. Rotation begins in Sprint 2 as documented in `Team/Members-and-Roles`.
- All team members are expected to attend daily scrums and contribute to the sprint backlog.
- The Sprint Review for Sprint 1 is attended by the Product Owner (practitioner).
- The Midterm Release includes the deliverables from Sprints 1 to 4. Sprint 1 contributes the foundation.
- The Final Release includes the complete product delivered across Sprints 1 to 7.

## References

- [Product Backlog](Artifacts/Product-Backlog)
- [User Stories](Artifacts/User-Stories)
- [User Stories as Work Items](Artifacts/User-Stories-Work-Items)
- [Epics](Artifacts/Epics)
- [Definition of Ready](Project/Definition-of-Ready)
- [Definition of Done](Project/Definition-of-Done)
- [Methodology/Labels](Methodology/Labels)
- [Methodology/Epics-and-Milestones](Methodology/Epics-and-Milestones)
- [Methodology/Boards](Methodology/Boards)
- [Sprint 1 Planning Notes](Artifacts/Meeting-Notes/Sprint-01-Planning)
- [Sprint 1 Retrospective](Artifacts/Retrospectives/Sprint-01-Retrospective)