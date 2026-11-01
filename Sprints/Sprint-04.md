---
title: Sprint-04
---
# Sprint 04

## Status
Ready for Sprint Planning on 2026-10-27. Final backlog confirmation during the ceremony.

## Sprint Details

| Field | Value |
|-------|-------|
| Sprint Number | 4 |
| Start Date | 2026-10-27 |
| End Date | 2026-11-03 |
| Duration | 1 week |
| Scrum Master | Gabriel Mamani (@Gadrilee) |
| Tech Lead | Gabriel Mamani (@Gadrilee) |
| Product Owner | Juan Esteves (@juan.esteves.jalauniversity) |
| Ceremony Location | Microsoft Teams |
| Board | Qatu - Kanban (subgroup level) |

## Sprint Goal

**Close ALL carryover and deliver a fully integrated, pre-release-ready product.**

By the end of Sprint 4, the team will have:

- Closed every carryover story from Sprint 3 (US-06, US-07, US-09, US-10, US-11) — no exceptions.
- Continued hardening of US-25 (RLS) and US-26 (rate limiting) to full coverage.
- Delivered the two pending feature stories (US-03 Social Login, US-04 Profile Management).
- Completed the auth session refactor (US-35): bearer tokens replaced with HttpOnly cookies, plus `/logout`, `/me`, and `/refresh` endpoints. This is a foundational security change that MUST ship before any further feature development.
- Zero carryover into Sprint 5. Everything committed in Sprint 4 is Done and merged before the Review.

Sprint 4 is not a feature-expansion sprint. It is a **stabilization sprint**. The priority is making what we already have work correctly, not adding more surface area.

## Sprint 3 Review Summary

See [Sprint 3](Sprints/Sprint-03) for the full review.

- **Delivered:** US-01, US-02, US-05, US-08, US-24
- **Partial:** US-25, US-26
- **Carried over to Sprint 4:** US-06, US-07, US-09, US-10, US-11

## Carryover from Sprint 3

| Story ID | Title | Estimate (SP) | Type | Reason |
|----------|-------|---------------|------|--------|
| US-06 | Search Products (frontend) | 5 | Feature | Backend delivered. Frontend search UI + filter integration not implemented. |
| US-07 | View Product Detail (frontend) | 3 | Feature | Backend `GET /v1/products/:id` delivered. Detail page not implemented. |
| US-09 | Update or Remove Cart Items | 2 | Feature | Needs `GET /cart` frontend integration (backend `PATCH`/`DELETE` already exist) |
| US-10 | Checkout | 8 | Feature | Full checkout transaction (order + items + payment + inventory) — see [SP-14](Methodology/Spikes-and-PoC/SP-14-Message-Broker), [ADR-014](Architecture/ADR/ADR-014-Message-Broker), [Checkout-and-Messaging](Architecture/Checkout-and-Messaging). |
| US-11 | View Order History | 3 | Feature | Needs `GET /orders` integration |

**Total carryover estimate:** 21 SP

**Mandatory:** These 5 stories MUST be closed in Sprint 4. Deferring any of them is not allowed.

## Security Hardening (continuing)

These stories were partially delivered in previous sprints. Sprint 4 completes them.

| Story ID | Title | Estimate (SP) | Notes |
|----------|-------|---------------|-------|
| US-25 | Row Level Security Policies | 8 | Audit every table, every policy, every role. Close gaps left from incremental feature delivery. |
| US-26 | Rate Limiting and Secure Headers | 3 | Uniform coverage across all endpoints. Verify Helmet CSP, HSTS, X-Frame-Options on every route. |

## New Features (Sprint 4)

| Story ID | Title | Estimate (SP) | Priority | Notes |
|----------|-------|---------------|----------|-------|
| US-03 | Social Login | 5 | Could | Google OAuth via Supabase. Deferred from Sprint 1 — see [SP-13](Methodology/Spikes-and-PoC/SP-13-OAuth-Social-Login), [ADR-013](Architecture/ADR/ADR-013-OAuth-Social-Login), [OAuth-Flow](Architecture/OAuth-Flow). |
| US-04 | Profile Management | 3 | Should | View/edit profile. Deferred from Sprint 1. |

Both are pending stories from the original backlog and complete the EP-01 Authentication epic.

## New Technical Story — Auth Session Refactor

| Story ID | Title | Estimate (SP) | Priority | Notes |
|----------|-------|---------------|----------|-------|
| US-35 | Auth Session Refactor (HttpOnly Cookies) | 5 | Must | Bearer → HttpOnly cookies + `/logout` + `/me` + `/refresh`. See ADR-012 and SP-12 for the design decision. |

**Rationale:** The current auth flow uses `localStorage` for JWT storage, which is exposed to XSS. ADR-011 documented this as a known MVP limitation and deferred the migration. Sprint 4 is the right time to fix it because:

1. The auth foundation is stable and tested.
2. No auth-adjacent feature is in flight (Sprint 4 is stabilization).
3. Pre-release requires the strongest security posture.

**This story MUST be delivered before any Sprint 5 feature work begins.** It is a blocker for the pre-release.

## Sprint Backlog Summary

| Category | Stories | Total SP |
|----------|---------|----------|
| Carryover features (MANDATORY) | US-06, US-07, US-09, US-10, US-11 | 21 |
| Security hardening | US-25, US-26 | 11 |
| New features | US-03, US-04 | 8 |
| Auth refactor | US-35 | 5 |
| **Total committed** | | **45 SP** |

**Capacity reality check:** At the established velocity of 13–16 SP per sprint, 45 SP is more than double the historical velocity. The team MUST acknowledge this during Sprint Planning and make explicit trade-offs. The mandatory priority order is:

1. **Carryover features** (21 SP) — non-negotiable, closes Sprint 3 debt.
2. **Auth refactor** (5 SP) — blocks pre-release.
3. **Security hardening** (11 SP) — required for pre-release quality.
4. **New features** (8 SP) — deferred if capacity is insufficient.

If, at Sprint Planning, the team decides 45 SP is unachievable, the drop order is:

- Defer US-03 (Social Login) and US-04 (Profile Management) to Sprint 5.
- Keep ALL carryover + auth refactor + security hardening.

Under no circumstances should the sprint close with carryover again.

## Story Dependencies

```mermaid
graph LR
    US35[US-35: Auth Refactor] --> US09[US-09: Cart Update]
    US35 --> US10[US-10: Checkout]
    US35 --> US11[US-11: Order History]
    US06[US-06: Search] --> US07[US-07: Product Detail]
    US25[US-25: RLS] --> US10
    US26[US-26: Rate Limiting] --> US35
```

- US-35 (auth refactor) is a soft dependency for US-09, US-10, US-11 — the HttpOnly cookie flow changes how the frontend makes authenticated requests. Do US-35 first, then the cart/order features can be built on top of the final auth flow.
- US-06 and US-07 are sequential: search filters feed into product detail navigation.

## Technical Tasks (Not Counted in Velocity)

| Task ID | Title | Estimate (hours) | Owner |
|---------|-------|------------------|-------|
| T-16 | Create SP-12 and ADR-012 for HttpOnly cookie sessions | 2 | @Gadrilee |
| T-17 | Create US-35 GitLab issue with full acceptance criteria | 1 | @Gadrilee |
| T-18 | Update `Home.md` and Wiki indexes with Sprint 4 + new ADR + new Spike | 1 | @Gadrilee |
| T-19 | Prepare Sprint 4 Planning notes in Wiki | 1 | @Gadrilee |

## Definition of Ready and Definition of Done

The Definition of Ready and Done remain unchanged from Sprint 3.

### DoR Checklist Applied to Sprint 4 Stories

| Story | DoR Met? | Notes |
|-------|----------|-------|
| US-03 | Yes | Backend: Supabase OAuth support (native). Frontend: social button placeholder exists. |
| US-04 | Yes | Backend: `profiles` table exists. Frontend: settings page TBD. |
| US-06 | Yes | Backend search delivered. Frontend UI plan exists. |
| US-07 | Yes | Backend detail endpoint delivered. Frontend UI plan exists. |
| US-09 | Yes | Backend PATCH/DELETE delivered. Requires GET /cart (deferred delivery in this sprint). |
| US-10 | Yes | Full stack. Backend transaction design documented. |
| US-11 | Yes | Backend `GET /orders` to be verified. |
| US-25 | Yes | Audit checklist defined. |
| US-26 | Yes | Uniform coverage checklist defined. |
| US-35 | Yes | ADR-012 and SP-12 document the decision and implementation plan. |

### DoD Applied to Sprint 4

- Code reviewed and merged.
- Unit tests pass (Jasmine for frontend, Vitest for backend).
- Integration tests pass (Puppeteer for auth flow).
- Acceptance criteria verified manually.
- UI integrates exactly with the Figma design system.
- No critical or high-severity bugs.
- **Zero carryover.** Every committed story must be Done or explicitly moved to Sprint 5 with PO approval before the Review closes.

## Ceremonies

### Sprint Planning - 2026-10-27

| Field | Value |
|-------|-------|
| Date | 2026-10-27 |
| Time | Within the 85-minute laboratory slot |
| Duration | 85 minutes total for Sprint 3 Review, Sprint 3 Retrospective, Sprint 4 Planning, and Daily |
| Location | Microsoft Teams |
| Facilitator | Gabriel Mamani |
| Participants | All members + Product Owner |

The 85-minute slot covers four ceremonies:

1. **Sprint 3 Review** (20 min): Demo US-01, US-02, US-05, US-08, US-24. Be transparent about carryover (US-06, US-07, US-09, US-10, US-11) and partial (US-25, US-26).
2. **Sprint 3 Retrospective** (20 min): Padlet board review (Leonardo to share link).
3. **Sprint 4 Planning** (30 min): Confirm backlog, assign owners, review capacity reality (45 SP committed vs 13-16 historic velocity).
4. **Daily Scrum** (15 min): First daily for Sprint 4.

### Daily Scrums

| Date | Time | Duration | Location |
|------|------|----------|----------|
| 2026-10-28 | TBD | 15 min | Microsoft Teams |
| 2026-10-29 | TBD | 15 min | Microsoft Teams |
| 2026-10-30 | TBD | 15 min | Microsoft Teams |
| 2026-11-02 | TBD | 15 min | Microsoft Teams |

### Sprint Review - 2026-11-03

| Field | Value |
|-------|-------|
| Date | 2026-11-03 |
| Duration | 20 minutes |
| Location | Microsoft Teams |
| Participants | All members + Product Owner |
| Format | Demo of completed stories to the Product Owner |

### Sprint Retrospective - 2026-11-03

| Field | Value |
|-------|-------|
| Date | 2026-11-03 |
| Duration | 20 minutes |
| Location | Microsoft Teams |
| Facilitator | Gabriel Mamani |
| Format | Padlet (Asynchronous) + Team Interaction |

**Link to Padlet:** TBD (Gabriel to create and share before Nov 3).

## Sprint Risk and Impediments

| Risk | Likelihood | Impact | Mitigation | Status |
|------|------------|--------|------------|--------|
| 45 SP is more than double historical velocity | High | High | Team must explicitly deprioritize US-03 and US-04 at planning if capacity is insufficient. Do not commit to more than can be finished. | Open |
| Auth refactor (US-35) touches both backend and frontend | Medium | High | Deliver as one PR with full test coverage. Feature-flag if needed for rollback. | Open |
| HttpOnly cookies require CORS + CSRF handling | Medium | High | Spike (SP-12) must be completed before implementation begins. | Open |
| Cart/order features (US-09/10/11) depend on auth refactor | Medium | Medium | Sequence: US-35 first, then cart/order. If US-35 slips, cart/order slips with it. | Open |
| Sprint 3 left partial US-25/US-26 | High | Medium | Dedicate focused time to audit. Do not leave partial again. | Open |
| First-time Scrum Master for Sprint 4 (Gabriel) | Medium | Low | Alejandro and Agustin will support with ceremony notes and tracking. | Open |

## Notes

- Sprint 4 is a **stabilization sprint** with a **pre-release gate**. The goal is a product that can be demoed to stakeholders without a list of "known incomplete features."
- The auth session refactor is the single most important piece of technical work in this sprint. It closes a documented security gap (ADR-011) and unblocks every subsequent feature that requires authenticated calls.
- Carryover is at 21 SP — this alone exceeds the historical velocity. Feature additions (US-03, US-04) must be treated as optional.
- The Sprint 4 Review is the last gate before the team declares "pre-release ready." If carryover remains, the pre-release slips to Sprint 5.
- Gabriel Mamani assumes Scrum Master and Tech Lead for Sprint 4.

## References

- [Sprint 01](Sprints/Sprint-01)
- [Sprint 02](Sprints/Sprint-02)
- [Sprint 03](Sprints/Sprint-03)
- [ADR-012: Auth Session (HttpOnly Cookies)](Architecture/ADR/ADR-012-Auth-Session-HttpOnly) — to be created in WIKI-03
- [SP-12: Auth Session Strategy](Methodology/Spikes-and-PoC/SP-12-Auth-Session-HttpOnly) — to be created in WIKI-03
- [Product Backlog](Artifacts/Product-Backlog)
- [User Stories](Artifacts/User-Stories)
- [Epics](Artifacts/Epics)
- [Definition of Ready](Project/Definition-of-Ready)
- [Definition of Done](Project/Definition-of-Done)
- [Sprint 3 Retrospective](Artifacts/Retrospectives/Sprint-03-Retrospective) — to be created after Sprint 3 Retro ceremony
