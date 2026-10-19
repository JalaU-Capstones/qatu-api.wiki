---
title: Sprint-02
---
# Sprint 02

## Status
Ready for Sprint Planning on 2026-10-13. Final backlog confirmation during the ceremony.

## Sprint Details

| Field | Value |
|-------|-------|
| Sprint Number | 2 |
| Start Date | 2026-10-13 |
| End Date | 2026-10-20 |
| Duration | 1 week |
| Scrum Master | Agustin Mounier (@agusmounier) |
| Tech Lead | Agustin Mounier (@agusmounier) |
| Product Owner | Juan Esteves (@juan.esteves.jalauniversity) |
| Ceremony Location | Microsoft Teams |
| Board | Qatu - Kanban (subgroup level) |

## Sprint Goal

Deliver the public product catalog and search experience, and complete the security foundation for the API.

By the end of Sprint 2, the team will have:

- A working product catalog with pagination, search, and filters.
- A product detail page showing all relevant fields, seller information, and ratings.
- Input validation (Joi) applied to all endpoints.
- Row Level Security (RLS) enforced on all application tables.
- Rate limiting and security headers applied to the API.
- The catalog is publicly accessible without authentication.

## Carryover from Sprint 1

The following items may carry over from Sprint 1 depending on the outcome of the Sprint 1 Review and Retrospective. They are confirmed during Sprint Planning.

| Story ID | Title | Estimate (SP) | Reason |
|----------|-------|---------------|--------|
| US-24 | Input Validation | 5 | Stretch story in Sprint 1; likely deferred |
| US-25 | Row Level Security Policies | 8 | Stretch story in Sprint 1; likely deferred |

These stories are prioritized in Sprint 2 if not completed. If both carry over, they consume 13 SP of the sprint capacity.

## Capacity Planning

### Team Availability

| Member | Role | Available Hours (Sprint 2) | Notes |
|--------|------|----------------------------|-------|
| Agustin Mounier | Scrum Master, Tech Lead, Developer | ~10 hours | Also responsible for ceremonies, planning notes, retrospective |
| Alejandro Botina | Developer | ~10 hours | Handover from Sprint 1 |
| Leonardo Pitre | Developer | ~10 hours | |
| Gabriel Mamani | Developer | ~10 hours | |
| **Total** | | **~40 hours** | Baseline from Sprint 1 |

### Velocity Baseline

Sprint 1 established the baseline velocity. The actual velocity is calculated at the end of Sprint 1 and used to calibrate Sprint 2.

- **Sprint 1 committed:** 13 SP
- **Sprint 1 actual:** TBD (recorded at Sprint 1 Review)
- **Sprint 2 estimated capacity:** 13 to 18 SP (same range as Sprint 1)

If Sprint 1 completed 13 SP, Sprint 2 targets 13 SP. If Sprint 1 completed more or fewer, the estimate adjusts accordingly.

## Sprint Backlog

The following User Stories are the **proposed** Sprint 2 backlog. Final commitment is confirmed during Sprint Planning on 2026-10-13.

### Catalog and Search (EP-02)

| Story ID | Title | Estimate (SP) | Owner | Priority |
|----------|-------|---------------|-------|----------|
| US-05 | Browse Catalog | 3 | @CodeWithBotinaOficial | Must |
| US-06 | Search Products | 5 | @Gadrilee | Must |
| US-07 | View Product Detail | 3 | @agusmounier | Must |

**Subtotal:** 11 SP

### Security Foundation (EP-09)

| Story ID | Title | Estimate (SP) | Owner | Priority |
|----------|-------|---------------|-------|----------|
| US-24 | Input Validation | 5 | @Leotopo | Must |
| US-25 | Row Level Security Policies | 8 | TBD | Must |
| US-26 | Rate Limiting and Secure Headers | 3 | TBD | Must |

**Subtotal:** 16 SP

### Proposed Commitment

If US-24 and US-25 were completed in Sprint 1, the proposed Sprint 2 backlog is:

| Story ID | Title | Estimate (SP) |
|----------|-------|---------------|
| US-05 | Browse Catalog | 3 |
| US-06 | Search Products | 5 |
| US-07 | View Product Detail | 3 |
| US-26 | Rate Limiting and Secure Headers | 3 |
| **Total** | | **14 SP** |

If US-24 and US-25 carry over from Sprint 1, they are prioritized first, and US-07 is deferred to Sprint 3 if capacity is insufficient.

### Deferred to Sprint 3

The following stories are deferred if Sprint 2 cannot accommodate them:

- US-07: View Product Detail (if US-24 and US-25 both carry over)

### Stretch Stories

If capacity permits after committed stories pass DoD:

| Story ID | Title | Estimate (SP) | Notes |
|----------|-------|---------------|-------|
| US-04 | Profile Management | 3 | Enables profile editing for Sprint 3 |
| US-28 | Responsive Design | 8 | Large; better suited for a dedicated sprint |

## Story Dependencies

```mermaid
graph LR
    US24[US-24: Input Validation] --> US05[US-05: Browse Catalog]
    US24 --> US06[US-06: Search Products]
    US24 --> US07[US-07: View Product Detail]
    US25[US-25: RLS Policies] --> US05
    US25 --> US06
    US25 --> US07
    US26[US-26: Rate Limiting] --> US05
    US26 --> US06
    US05 --> US06
    US06 --> US07
```

- US-24 and US-25 unblock the catalog stories by ensuring the API is secure and data access is controlled.
- US-05, US-06, and US-07 are sequenced: browse first, then search, then detail.
- US-26 is independent and can be delivered in parallel.

## Technical Tasks (Not Counted in Velocity)

The following tasks must be completed but are not counted as story points. They are tracked as Issues with `type::task`.

| Task ID | Title | Estimate (hours) | Owner |
|---------|-------|------------------|-------|
| T-07 | Handover notes from Sprint 1 (Sprint 1 retrospective actions) | 1 | @CodeWithBotinaOficial |
| T-08 | Publish Sprint 2 Planning notes | 1 | Agustin |
| T-09 | Update Wiki with Sprint 1 retrospective outcomes | 1 | @CodeWithBotinaOficial |
| T-10 | Configure k6 scripts baseline for performance tests | 2 | @CodeWithBotinaOficial |
| T-11 | Prepare mockups in Figma for catalog screens (SC-04, SC-05, SC-06) | 3 | @CodeWithBotinaOficial, @Gadrilee |

These tasks are created as Issues in the appropriate repository with the `type::task` label.

## Definition of Ready and Definition of Done

The Definition of Ready and Definition of Done were approved in Sprint 1 and apply to Sprint 2 without changes. Drafts are available at:

- [Definition of Ready](Project/Definition-of-Ready)
- [Definition of Done](Project/Definition-of-Done)

### DoR Checklist Applied to Sprint 2 Stories

| Story | DoR Met? | Notes |
|-------|----------|-------|
| US-05 | Yes | Acceptance criteria documented, estimate assigned, priority set |
| US-06 | Yes | Acceptance criteria documented, estimate assigned, priority set |
| US-07 | Yes | Acceptance criteria documented, estimate assigned, priority set |
| US-24 | Yes | Acceptance criteria documented, estimate assigned, priority set |
| US-25 | Yes | Acceptance criteria documented, estimate assigned, priority set |
| US-26 | Yes | Acceptance criteria documented, estimate assigned, priority set |

### DoD Applied to Sprint 2

Every Sprint 2 story must meet the same DoD as Sprint 1:

- Code reviewed and merged.
- Unit tests pass with coverage targets.
- Integration tests pass where applicable.
- Acceptance criteria verified.
- API documentation (OpenAPI) updated.
- Wiki updated if architectural decisions changed.
- No critical or high-severity bugs.

## Ceremonies

### Sprint Planning - 2026-10-13

| Field | Value |
|-------|-------|
| Date | 2026-10-13 |
| Time | Within the 85-minute laboratory slot (after the 45-minute concept review) |
| Duration | 85 minutes total for Sprint 1 Review, Sprint 1 Retrospective, Sprint 2 Planning, and Daily |
| Location | Microsoft Teams |
| Facilitator | Agustin Mounier |
| Participants | All members + Product Owner |

The 85-minute slot covers four ceremonies:

1. **Sprint 1 Review** (20 min): Demo of Sprint 1 deliverables to the Product Owner.
2. **Sprint 1 Retrospective** (20 min): Start-Stop-Continue for Sprint 1.
3. **Sprint 2 Planning** (30 min): Confirm Sprint 2 backlog, assign owners, review DoR and DoD.
4. **Daily Scrum** (15 min): First daily for Sprint 2.

### Daily Scrums

| Date | Time | Duration | Location |
|------|------|----------|----------|
| 2026-10-14 | TBD | 15 min | Microsoft Teams |
| 2026-10-15 | TBD | 15 min | Microsoft Teams |
| 2026-10-16 | TBD | 15 min | Microsoft Teams |
| 2026-10-19 | TBD | 15 min | Microsoft Teams |

**Note:** Daily scrums are held Monday to Friday. There is no Daily on Saturday or Sunday.

### Sprint Review - 2026-10-20

| Field | Value |
|-------|-------|
| Date | 2026-10-20 |
| Duration | 20 minutes |
| Location | Microsoft Teams |
| Participants | All members + Product Owner |
| Format | Demo of completed stories to the Product Owner |

### Sprint Retrospective - 2026-10-20

| Field | Value |
|-------|-------|
| Date | 2026-10-20 |
| Duration | 20 minutes |
| Location | Microsoft Teams |
| Facilitator | Agustin Mounier |
| Format | Start-Stop-Continue |

## Sprint Planning Agenda (85 minutes)

The Scrum Master follows this agenda during the 85-minute laboratory slot.

| Time | Activity | Facilitator | Output |
|------|----------|-------------|--------|
| 00:00 - 00:20 | Sprint 1 Review: Demo completed stories to the Product Owner | Alejandro Botina | Review notes, Product Owner feedback |
| 00:20 - 00:40 | Sprint 1 Retrospective: Start-Stop-Continue | Alejandro Botina | Retrospective notes, action items |
| 00:40 - 01:00 | Sprint 2 Planning: Confirm sprint goal, capacity, backlog, owners | Agustin Mounier | Committed Sprint Backlog |
| 01:00 - 01:10 | Sprint 2 Planning: Confirm DoR and DoD still apply, review dependencies | Agustin Mounier | Approved DoR/DoD |
| 01:10 - 01:25 | Daily Scrum: First daily for Sprint 2 | Agustin Mounier | Daily notes |

**Outputs to capture during the ceremony:**

- Sprint 1 Review notes and Product Owner feedback.
- Sprint 1 Retrospective notes with action items.
- Confirmed Sprint 2 Backlog with owners.
- First Daily Scrum notes.
- All outputs documented in `Artifacts/Meeting-Notes/Sprint-02-Planning`.

## Sprint Risk and Impediments

| Risk | Likelihood | Impact | Mitigation | Status |
|------|------------|--------|------------|--------|
| Sprint 1 carryover reduces Sprint 2 capacity | Medium | High | Prioritize US-24 and US-25 if they carry over. Defer US-07 if needed. | Open |
| Catalog performance degrades with search filters | Low | Medium | Add indexes as defined in the data model. Test with k6 in Sprint 6. | Open |
| RLS policies break legitimate access | Medium | High | Test each policy with the appropriate role. Use Testcontainers for integration tests. | Open |
| Full-text search in PostgreSQL requires tuning | Low | Medium | Use the `simple` configuration. Add GIN index. Monitor query plans. | Open |
| Team member unavailability | Medium | Medium | Cross-training, documented decisions, flexible task assignment. | Open |
| Mockups for catalog screens not ready in time | Medium | Medium | Assign mockup tasks in Sprint Planning. Use Lovable with the templates from the Mockups Guide. | Open |

## Preparation Checklist for the Scrum Master (2026-10-12)

This checklist ensures everything is ready before the Sprint 2 Planning ceremony.

### Before the Ceremony

- [ ] Confirm Sprint 1 Review notes are documented in `Artifacts/Meeting-Notes/Sprint-01-Review`.
- [ ] Confirm Sprint 1 Retrospective notes are documented in `Artifacts/Retrospectives/Sprint-01-Retrospective`.
- [ ] Confirm Sprint 1 outcomes (completed stories, carryover, velocity) are captured.
- [x] Verify Sprint 1 stories are moved to `status::done` in the Qatu - Kanban board.
- [ ] Verify carryover stories (US-24, US-25 if applicable) remain in `status::todo` or `status::in-progress`.
- [ ] Prepare the Sprint 2 Planning notes page in the Wiki: `Artifacts/Meeting-Notes/Sprint-02-Planning`.
- [ ] Prepare the Sprint 2 Retrospective placeholder page: `Artifacts/Retrospectives/Sprint-02-Retrospective`.
- [ ] Prepare the Sprint 2 Review placeholder page: `Artifacts/Meeting-Notes/Sprint-02-Review`.
- [ ] Open the Sprint 2 page in the Wiki for reference during the ceremony.
- [ ] Assign `@agusmounier` as Scrum Master and Tech Lead for Sprint 2 in `Team/Members-and-Roles`.
- [ ] Notify the team that the rotation has begun: Sprint 2 is Agustin's sprint.

### During the Ceremony

- [ ] Facilitate the four ceremonies in the 85-minute slot following the agenda above.
- [ ] Confirm Sprint 2 Backlog and assign owners.
- [ ] Review DoR and DoD.
- [ ] Record decisions, action items, and blockers in the Planning notes.
- [ ] Assign Milestones and Assignees to the committed Issues in GitLab.
- [ ] Confirm the Qatu - Kanban board reflects the committed Sprint Backlog.

### After the Ceremony

- [ ] Publish Sprint 2 Planning notes in the Wiki.
- [ ] Update the Sprint 2 page with the confirmed backlog and owners.
- [ ] Send a summary to the team via Microsoft Teams.
- [ ] Ensure the first Daily Scrum for Sprint 2 is scheduled for 2026-10-14.
- [ ] Hand over Sprint 1 retrospective action items to the appropriate owners.

## Notes

- Sprint 2 is the first sprint with the full Scrumban cadence after the Sprint 1 foundation.
- The Scrum Master and Tech Lead rotation begins in Sprint 2. Agustin Mounier takes both roles.
- Sprint 2 delivers the first public-facing features of the marketplace: the catalog.
- The Midterm Release includes Sprints 1 to 4. Sprint 2 contributes the catalog and the security foundation.
- The catalog uses PostgreSQL full-text search with the `simple` configuration and GIN index on `search_vector`.
- Mockups for catalog screens (SC-04, SC-05, SC-06) are required before frontend implementation. Use the `Artifacts/Design/Mockups-Guide`.

## References

- [Sprint 1](Sprints/Sprint-01)
- [Product Backlog](Artifacts/Product-Backlog)
- [User Stories](Artifacts/User-Stories)
- [User Stories as Work Items](Artifacts/User-Stories-Work-Items)
- [Epics](Artifacts/Epics)
- [Definition of Ready](Project/Definition-of-Ready)
- [Definition of Done](Project/Definition-of-Done)
- [Methodology/Labels](Methodology/Labels-)
- [Methodology/Epics-and-Milestones](Methodology/Epics-and-Milestones)
- [Methodology/Boards](Methodology/Boards)
- [Sprint 1 Planning Notes](Artifacts/Meeting-Notes/Sprint-01-Planning)
- [Sprint 1 Retrospective](Artifacts/Retrospectives/Sprint-01-Retrospective)
- [Mockups Guide](Artifacts/Design/Mockups-Guide)
- [Architecture/Data-Model](Architecture/Data-Model)
- [Architecture/Testing-Strategy](Architecture/Testing-Strategy)