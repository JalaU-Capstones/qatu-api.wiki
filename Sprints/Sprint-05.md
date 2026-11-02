# Sprint 05

## Status
Ready for Sprint Planning on 2026-11-03. Final backlog confirmation during the ceremony.

## Sprint Details
| Field | Value |
|-------|-------|
| Sprint Number | 5 |
| Start Date | 2026-11-03 |
| End Date | 2026-11-10 |
| Duration | 1 week |
| Scrum Master | Alejandro Botina (@CodeWithBotinaOficial) |
| Tech Lead | Alejandro Botina (@CodeWithBotinaOficial) |
| Product Owner | Juan Esteves (@juan.esteves.jalauniversity) |
| Ceremony Location | Microsoft Teams |
| Board | Qatu - Kanban (subgroup level) |

## Sprint Goal
**Close the remaining authentication and checkout carryover, and deliver the Seller Workflow (EP-05).**

By the end of Sprint 5, the team will have:
- Finalized the Checkout flow (US-10) — Frontend integration.
- Completed the Profile Management UI (US-04) — including the new OAuth account handling.
- Completed the Social Login frontend integration (US-03).
- Delivered the Seller Management suite (US-12, US-13, US-14, US-15) allowing buyers to apply and admins to approve.

## Carryover from Sprint 4

| Story ID | Title | Estimate (SP) | Reason |
|----------|-------|---------------|--------|
| US-10 | Checkout | 8 | Backend in review; Frontend pending. |
| US-03 | Social Login | 5 | Backend implemented; Frontend in planning. |
| US-04 | Profile Management | 3 | In development. |

**Total carryover:** 16 SP

## New Stories (Sprint 5 Focus)

| Story ID | Title | Estimate (SP) | Priority |
|----------|-------|---------------|----------|
| US-12 | Seller View Orders | 5 | Must |
| US-13 | Update Order Status | 3 | Must |
| US-14 | Apply as Seller | 5 | Must |
| US-15 | Approve or Reject Seller Application | 5 | Must |

**Total new work:** 18 SP

## Sprint Backlog Summary

| Category | Stories | Total SP |
|----------|---------|----------|
| Carryover | US-10, US-03, US-04 | 16 |
| Seller Workflow | US-12, US-13, US-14, US-15 | 18 |
| **Total committed** | | **34 SP** |

**Capacity reality check:** 34 SP is above the historical velocity (13-16 SP). The team must prioritize the Seller Workflow (US-12 to US-15) as it represents the new feature value for the sprint. US-10 and US-04 are mandatory, while US-03 can be deferred if capacity is insufficient.

## Technical Notes & Dependencies
- **OAuth / Account Management:** The decision in ADR-015 means US-04 (Profile) will only handle profile fields, not account linking. No extra UI is needed.
- **US-04 (Profile):** Includes editing `full_name`, `bio`, `locale`, and `avatar_path` via `PATCH /v1/profiles/me`. It ALSO requires a new endpoint `PATCH /v1/auth/password` (see ADR-015 addendum) to handle password changes securely without exposing JWTs to the frontend.
- **US-10 (Checkout):** Requires backend to be merged. Frontend needs to integrate the `/v1/orders` endpoint and the `?include=product` cart flow.
- **US-14 / US-15:** Requires a new `Admin` view. The team should leverage the `.q-btn` and `.q-glass-panel` design system.

## Ceremonies
### Sprint Planning - 2026-11-03
- 85 minutes total.
- Review Sprint 4, Retrospective, Plan Sprint 5.

### Sprint Review - 2026-11-10
- Demo of Seller Workflow + Checkout.

### Sprint Retrospective - 2026-11-10
- Padlet board review.

## References
- [Sprint 04](Sprints/Sprint-04)
- [Product Backlog](Artifacts/Product-Backlog)
- [ADR-015: Account Management](Architecture/ADR/ADR-015-Account-Management)
