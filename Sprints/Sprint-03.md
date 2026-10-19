---
title: Sprint-03
---
# Sprint 03

## Status
Ready for Sprint Planning on 2026-10-20. Final backlog confirmation during the ceremony.

## Sprint Details

| Field | Value |
|-------|-------|
| Sprint Number | 3 |
| Start Date | 2026-10-20 |
| End Date | 2026-10-27 |
| Duration | 1 week |
| Scrum Master | Leonardo Pitre (@Leotopo) |
| Tech Lead | Leonardo Pitre (@Leotopo) |
| Product Owner | Juan Esteves (@juan.esteves.jalauniversity) |
| Ceremony Location | Microsoft Teams |
| Board | Qatu - Kanban (subgroup level) |

## Sprint 2 Review: Expected vs. Actual

Before planning Sprint 3, the team needs to acknowledge the reality of the Sprint 2 Review. The team overestimated its capacity and the complexity of integrating the frontend while building the backend.

### What was expected in the Sprint 2 Review (Oct 20)
- A fully working product catalog (Frontend + Backend) with pagination, search, and filters.
- A product detail page (Frontend + Backend).
- Input validation (Joi) and Rate Limiting applied to all endpoints.
- Row Level Security (RLS) enforced on all tables.

### What will actually be presented in the Sprint 2 Review
- **Backend for US-05 (Browse Catalog):** Fully implemented and verified via API. The Merge Request is open, pending team review and merge.
- **Lab Week 3 (Homepage):** A massive visual milestone. The team implemented the Homepage layout using MVVM, Figma design tokens, and responsive design (Header, Navbar, Hero, Categories, Featured Stores, Footer).
- **What is missing:** The Authentication UI (Login/Register) is not started. The Catalog Frontend is not started. Search, Product Detail, and Security stories were not started.

### Action taken
The team recognizes that the missing Authentication UI is blocking the full user journey (a user cannot log in to add to cart). Therefore, Sprint 3 is pivoting to **unblock the UI** before continuing with the catalog features.

## Sprint Goal

Unblock the user journey by delivering the Authentication UI and integrating the Catalog Frontend, while completing the backend security foundation.

By the end of Sprint 3, the team will have:

- A working Login and Registration UI connected to the backend.
- The Homepage integrated with a basic client-side router.
- The Product Catalog Frontend (`/products`) consuming the already-built `GET /v1/products` API.
- Input validation (Joi) and Rate Limiting fully applied and tested.
- RLS policies verified (if time permits).

## Carryover from Sprint 2

The following stories were not completed in Sprint 2 and are carried over. They are prioritized in Sprint 3 based on the new sprint goal.

| Story ID | Title | Estimate (SP) | Reason |
|----------|-------|---------------|--------|
| US-01 | Buyer Registration (Frontend) | 3 | Backend is done, UI is missing. Critical blocker for user flow. |
| US-02 | Buyer Login (Frontend) | 2 | Backend is done, UI is missing. Critical blocker for user flow. |
| US-05 | Browse Catalog (Frontend) | 3 | Backend MR is open and ready. Frontend needs to consume it. |
| US-06 | Search Products | 5 | Backend and frontend not started. Deferred to Sprint 4. |
| US-07 | View Product Detail | 3 | Deferred to Sprint 4. |
| US-24 | Input Validation | 5 | Backend work. Can be done in parallel. |
| US-25 | Row Level Security Policies | 8 | Backend work. Can be done in parallel. |
| US-26 | Rate Limiting and Secure Headers | 3 | Backend work. |

## Capacity Planning

### Team Availability

| Member | Role | Available Hours (Sprint 3) | Notes |
|--------|------|----------------------------|-------|
| Leonardo Pitre | Scrum Master, Tech Lead, Developer | ~10 hours | Also responsible for ceremonies |
| Agustin Mounier | Developer | ~10 hours | |
| Alejandro Botina | Developer | ~10 hours | |
| Gabriel Mamani | Developer | ~10 hours | |
| **Total** | | **~40 hours** | |

### Velocity Baseline

- **Sprint 1 actual:** 13 SP
- **Sprint 2 actual:** TBD (Approx. 3 SP backend + Lab Work)
- **Sprint 3 estimated capacity:** 13 to 16 SP

Given the incomplete Sprint 2, the team will commit to a realistic, smaller scope to ensure everything is actually Done and merged.

## Sprint Backlog

The following User Stories are the **proposed** Sprint 3 backlog.

### Authentication UI (EP-01)

| Story ID | Title | Estimate (SP) | Owner | Priority |
|----------|-------|---------------|-------|----------|
| US-01 | Buyer Registration (Frontend) | 3 | @Leotopo | Must |
| US-02 | Buyer Login (Frontend) | 2 | @agusmounier | Must |

**Subtotal:** 5 SP

### Catalog (EP-02)

| Story ID | Title | Estimate (SP) | Owner | Priority |
|----------|-------|---------------|-------|----------|
| US-05 | Browse Catalog (Frontend) | 3 | @CodeWithBotinaOficial | Must |

**Subtotal:** 3 SP

### Security Foundation (EP-09)

| Story ID | Title | Estimate (SP) | Owner | Priority |
|----------|-------|---------------|-------|----------|
| US-24 | Input Validation | 5 | @Gadrilee | Must |
| US-26 | Rate Limiting and Secure Headers | 3 | @Gadrilee | Must |

**Subtotal:** 8 SP

### Proposed Commitment

| Story ID | Title | Estimate (SP) |
|----------|-------|---------------|
| US-01 | Buyer Registration (Frontend) | 3 |
| US-02 | Buyer Login (Frontend) | 2 |
| US-05 | Browse Catalog (Frontend) | 3 |
| US-24 | Input Validation | 5 |
| US-26 | Rate Limiting and Secure Headers | 3 |
| **Total** | | **16 SP** |

### Deferred to Sprint 4

The following stories are explicitly deferred:

- **US-06:** Search Products
- **US-07:** View Product Detail
- **US-25:** Row Level Security Policies (Large task, needs dedicated time)

## Technical Tasks (Not Counted in Velocity)

| Task ID | Title | Estimate (hours) | Owner |
|---------|-------|------------------|-------|
| T-12 | Implement client-side router to navigate between Home, Login, Register, Products | 3 | @CodeWithBotinaOficial |
| T-13 | Integrate the Lab Week 3 Homepage into the main application flow | 2 | @CodeWithBotinaOficial |
| T-14 | Merge US-05 Backend MR into `develop` | 1 | @CodeWithBotinaOficial |
| T-15 | Publish Sprint 3 Planning notes and update Wiki | 1 | @Leotopo |

## Story Dependencies

```mermaid
graph LR
    T12[T-12: Router] --> US01[US-01: Register UI]
    T12 --> US02[US-02: Login UI]
    T12 --> US05[US-05: Catalog UI]
    US01 --> US02
    US05 --> US06[US-06: Search - Deferred]
    US24[US-24: Input Validation] --> US05
    US26[US-26: Rate Limiting] --> US05
```

- The client-side router (T-12) is a hard dependency for all UI work.
- US-01 and US-02 are unblocked since the backend auth logic is done.
- US-05 Frontend is unblocked since the backend MR is ready.

## Definition of Ready and Definition of Done

The Definition of Ready and Done remain unchanged from Sprint 2.

### DoR Checklist Applied to Sprint 3 Stories

| Story | DoR Met? | Notes |
|-------|----------|-------|
| US-01 | Yes | Figma mockup ready. Backend ready. |
| US-02 | Yes | Figma mockup ready. Backend ready. |
| US-05 | Yes | Backend ready. API contract defined. |
| US-24 | Yes | Story documented. |
| US-26 | Yes | Story documented. |

### DoD Applied to Sprint 3

- Code reviewed and merged.
- Unit tests pass (Jasmine for frontend, Vitest for backend).
- Integration tests pass (if applicable).
- Acceptance criteria verified manually.
- **UI integrates exactly with the Figma design system.**
- No critical or high-severity bugs.

## Ceremonies

### Sprint Planning - 2026-10-20

| Field | Value |
|-------|-------|
| Date | 2026-10-20 |
| Time | Within the 85-minute laboratory slot |
| Duration | 85 minutes total for Sprint 2 Review, Sprint 2 Retrospective, Sprint 3 Planning, and Daily |
| Location | Microsoft Teams |
| Facilitator | Leonardo Pitre |
| Participants | All members + Product Owner |

The 85-minute slot covers four ceremonies:

1. **Sprint 2 Review** (20 min): Demo US-05 Backend and Lab Week 3 Homepage. Be transparent about missing stories.
2. **Sprint 2 Retrospective** (20 min): Review Padlet board.
3. **Sprint 3 Planning** (30 min): Confirm the pivot to Auth UI and Frontend integration.
4. **Daily Scrum** (15 min): First daily for Sprint 3.

### Daily Scrums

| Date | Time | Duration | Location |
|------|------|----------|----------|
| 2026-10-21 | TBD | 15 min | Microsoft Teams |
| 2026-10-22 | TBD | 15 min | Microsoft Teams |
| 2026-10-23 | TBD | 15 min | Microsoft Teams |
| 2026-10-26 | TBD | 15 min | Microsoft Teams |

### Sprint Review - 2026-10-27

| Field | Value |
|-------|-------|
| Date | 2026-10-27 |
| Duration | 20 minutes |
| Location | Microsoft Teams |
| Participants | All members + Product Owner |
| Format | Demo of completed stories to the Product Owner |

### Sprint Retrospective - 2026-10-27

| Field | Value |
|-------|-------|
| Date | 2026-10-27 |
| Duration | 20 minutes |
| Location | Microsoft Teams |
| Facilitator | Leonardo Pitre |
| Format | Padlet (Asynchronous) + Team Interaction |

**Link to Padlet:** TBD (Leonardo to create and share before Oct 27).

## Sprint Risk and Impediments

| Risk | Likelihood | Impact | Mitigation | Status |
|------|------------|--------|------------|--------|
| Frontend Auth integration is complex | Medium | High | Pair programming. Use the Figma mockups strictly. | Open |
| Router implementation breaks existing lab views | Medium | High | Keep the router simple (hash-based or history API). Test navigation. | Open |
| Team is still learning the design system | Medium | Medium | Refer to `Architecture/UI-Design-System`. Reuse existing components. | Open |
| Backend Security stories take too long | Medium | Medium | Prioritize US-24 and US-26 over US-25. | Open |
| Leonardo is a first-time Scrum Master | Medium | Low | Alejandro and Agustin will support with ceremony notes and tracking. | Open |

## Notes

- Sprint 3 is a **recovery sprint**. The goal is to unblock the user journey (Auth + Catalog frontend) and stabilize the application.
- The Lab Week 3 work (Homepage) is a major asset that will be integrated into the main app via the new router.
- The Padlet retrospective format is now standard. Leonardo will set up the board for Sprint 3.
- The backend MR for US-05 must be merged early in the sprint so frontend work is not blocked.

## References

- [Sprint 1](Sprints/Sprint-01)
- [Sprint 2](Sprints/Sprint-02)
- [Product Backlog](Artifacts/Product-Backlog)
- [User Stories](Artifacts/User-Stories)
- [Epics](Artifacts/Epics)
- [Definition of Ready](Project/Definition-of-Ready)
- [Definition of Done](Project/Definition-of-Done)
- [Architecture/UI-Design-System](Architecture/UI-Design-System)
- [Mockups Guide](Artifacts/Design/Mockups-Guide)
- [Sprint 2 Retrospective](Artifacts/Retrospectives/Sprint-02-Retrospective)