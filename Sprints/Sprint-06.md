# Sprint 06

## Status
Ready for Sprint Planning on 2026-11-10.

## Sprint Details
| Field | Value |
|-------|-------|
| Sprint Number | 6 |
| Start Date | 2026-11-10 |
| End Date | 2026-11-17 |
| Duration | 1 week |
| Scrum Master | Agustín Mounier (@agusmounier) |
| Tech Lead | Agustín Mounier (@agusmounier) |
| Product Owner | Juan Esteves (@juan.esteves.jalauniversity) |
| Ceremony Location | Microsoft Teams |
| Board | Qatu - Kanban (subgroup level) |

> **Role rotation:** Per [Members and Roles](../Team/Members-and-Roles), Sprint 6 rotates the Scrum Master and Tech Lead from Alejandro Botina (Sprint 5) to Agustín Mounier.

## Sprint Goal
**Close the Seller Workflow carryover (EP-05 + EP-04 seller orders) and open the seller product + admin reporting surface.**

By the end of Sprint 6, the team aims to deliver:
- US-12 + US-13 (Seller Orders) — closes the Sprint 5 carryover.
- US-14 + US-15 (Seller Application + Admin Approval) — closes the Sprint 5 carryover.
- US-16 + US-17 (Seller Product Create/Publish + Unpublish) — new seller CRUD surface.
- US-18 (Admin Reports) + US-19 (Admin Categories) — new admin surface.
- US-25 (RLS Policies) — OPTIONAL stretch, only if US-12 + US-13 are merged before 2026-11-14.

## Carryover from Sprint 5

| Story ID | Title | Estimate (SP) | Owner | Reason |
|----------|-------|---------------|-------|--------|
| US-12 | Seller View Orders | 5 | @Gadrilee | In progress at Sprint 5 close. |
| US-13 | Update Order Status | 3 | @Gadrilee | Blocked by US-12. |
| US-14 | Apply as Seller | 5 | @agusmounier | Not completed in Sprint 5. |
| US-15 | Approve or Reject Seller Application | 5 | @Leotopo | Not completed in Sprint 5. |

**Total carryover:** 18 SP

## New Stories (Sprint 6 Focus)

| Story ID | Title | Estimate (SP) | Priority | Owner | Optional? |
|----------|-------|---------------|----------|-------|-----------|
| US-16 | Create and Publish Product | 5 | Must | @CodeWithBotinaOficial | No |
| US-17 | Unpublish Product | 2 | Must | @CodeWithBotinaOficial | No |
| US-18 | View Reports | 8 | Should | @Leotopo | No (drop candidate if overloaded) |
| US-19 | Manage Categories | 3 | Should | @agusmounier | No |
| US-25 | Row Level Security Policies | 8 | Must | @Gadrilee | **Yes — stretch only** |

**Total new committed (excl. US-25):** 18 SP
**Total new (incl. US-25):** 26 SP

## Sprint Backlog Summary

| Category | Stories | Total SP |
|----------|---------|----------|
| Carryover | US-12, US-13, US-14, US-15 | 18 |
| Seller product CRUD | US-16, US-17 | 7 |
| Admin & reporting | US-18, US-19 | 11 |
| Security (OPTIONAL) | US-25 | 8 |
| **Total committed (excl. US-25)** | | **36 SP** |
| **Total incl. optional US-25** | | **44 SP** |

> **Capacity note:** 36 SP committed (or 44 SP max) is significantly above the historical velocity of 13–16 SP. The planning ceremony MUST acknowledge this. The drop order is: US-25 → US-18 → US-19. US-12, US-13, US-14, US-15 (carryover) and US-16 (seller product create) are non-negotiable because they close Sprint 5 debt and unblock buyer-facing catalog.

## Workload Distribution

| Owner | Stories | Committed SP | Max SP (incl. optional) | Extra role |
|-------|---------|--------------|--------------------------|------------|
| @agusmounier | US-14, US-19 | 8 | 8 | **Scrum Master + Tech Lead** |
| @Gadrilee | US-12, US-13 | 8 | 16 (+US-25) | — |
| @Leotopo | US-15, US-18 | 13 | 13 | — |
| @CodeWithBotinaOficial | US-16, US-17 | 7 | 7 | — |
| **Total** | | **36** | **44** | |

**Ownership rationale:**
- **@Gadrilee** continues the Orders domain (US-12 + US-13) from Sprint 5 and takes US-25 as an optional stretch (RLS policies for the seller orders view).
- **@agusmounier** closes his own carryover (US-14) and takes US-19 (admin categories) — extends the admin role-guard pattern he'll need for US-15, and matches his Scrum Master capacity.
- **@Leotopo** closes US-15 (admin seller applications) and takes US-18 (view reports) — reuses the admin view scaffold from US-15.
- **@CodeWithBotinaOficial** takes US-16 + US-17 (full seller product CRUD) as a fresh, self-contained scope now that containerization is complete.

## Definition of Done — Sprint 6

The Definition of Done from Sprint 5 applies unchanged, with these Sprint 6 additions:
- **Design system compliance:** every new UI screen uses `.q-btn` variants and `.q-glass-panel` as mandated in Sprint 5.
- **Visual matrix coverage:** every new route (`/seller/orders`, `/seller/apply`, `/seller/products`, `/seller/products/new`, `/admin/seller-applications`, `/admin/categories`, `/admin/reports`) must be registered in `scripts/visual-matrix.mjs`.
- **OpenAPI contract sync:** any endpoint consumed by a Sprint 6 story that is not yet in `openapi.yaml` must be added before merging the PR.
- **US-25 specific (if implemented):** RLS policy changes require a migration in `supabase/migrations/` (Supabase DB, not `src/infrastructure/persistence/migrations/`) AND an integration test proving cross-tenant access is denied.
- **Documentation:** each story updates `.docs/` in the relevant repo (`SELLER-ORDERS.md`, `SELLER-APPLICATION.md`, `ADMIN-SELLER-APPLICATIONS.md`, `SELLER-PRODUCT.md`, `ADMIN-REPORTS.md`, `ADMIN-CATEGORIES.md`, `RLS-POLICIES.md`).

## Sprint Risk and Impediments

| Risk | Likelihood | Impact | Mitigation | Status |
|------|------------|--------|------------|--------|
| 36 SP committed is 2x+ historical velocity (13–16 SP) | High | High | Drop order: US-25 → US-18 → US-19. Carryover (US-12–US-15) and US-16 are non-negotiable. | Open |
| @Leotopo has the highest committed load (13 SP: US-15 + US-18) | Medium | Medium | US-18 can slip to Sprint 7 if US-15 is not merged by 2026-11-14. | Open |
| US-13 blocked by US-12 (@Gadrilee) | Medium | Medium | Sequential dependency — US-13 starts only after US-12 is merged. Pair programming with @Leotopo (US-11 continuity) on Day 1. | Open |
| US-15 requires US-14 to have test data | Medium | Low | Develop in parallel against seeded fixtures; integration test runs once US-14 merges. | Open |
| US-25 touches RLS (security-critical) | Medium | High | Optional by design. Start only if US-12 + US-13 are merged and verified before 2026-11-14. Requires @CodeWithBotinaOficial review. | Open |
| Sprint Review must demo up to 7 stories in 20 minutes | Medium | Low | Pre-record demos during the sprint. Prioritize: US-14 + US-15 (epic closure), US-16 (new seller), US-12 + US-13 (orders). | Open |

## Ceremonies

### Sprint Planning - 2026-11-10
| Field | Value |
|-------|-------|
| Date | 2026-11-10 |
| Time | Within the 85-minute laboratory slot |
| Duration | 85 minutes total for Sprint 5 Review, Sprint 5 Retrospective, Sprint 6 Planning, and Daily |
| Location | Microsoft Teams |
| Facilitator | Agustín Mounier (@agusmounier) |
| Participants | All members + Product Owner |

The 85-minute slot covers four ceremonies:
1. **Sprint 5 Review** (20 min): Demo US-03, US-04, US-36. Confirm US-12, US-13, US-14, US-15 slipped to Sprint 6.
2. **Sprint 5 Retrospective** (20 min): Padlet board — link TBD (Agustín to create and share before 2026-11-10).
3. **Sprint 6 Planning** (30 min): Confirm backlog (36 SP committed + 8 SP optional US-25), assign owners, review capacity reality (36 SP vs 13–16 historic velocity), agree on drop order.
4. **Daily Scrum** (15 min): First daily for Sprint 6.

### Daily Scrums

| Date | Time | Duration | Location |
|------|------|----------|----------|
| 2026-11-11 | TBD | 15 min | Microsoft Teams |
| 2026-11-12 | TBD | 15 min | Microsoft Teams |
| 2026-11-13 | TBD | 15 min | Microsoft Teams |
| 2026-11-16 | TBD | 15 min | Microsoft Teams |

### Sprint Review - 2026-11-17
| Field | Value |
|-------|-------|
| Date | 2026-11-17 |
| Duration | 20 minutes |
| Location | Microsoft Teams |
| Participants | All members + Product Owner |
| Format | Demo of completed stories (target: US-12, US-13, US-14, US-15, US-16, US-17, US-19; optional US-18, US-25) |

### Sprint Retrospective - 2026-11-17
| Field | Value |
|-------|-------|
| Date | 2026-11-17 |
| Duration | 20 minutes |
| Location | Microsoft Teams |
| Facilitator | Agustín Mounier (@agusmounier) |
| Format | Padlet (Asynchronous) + Team Interaction |

**Link to Padlet:** TBD (Agustín to create and share before 2026-11-17).

## Contract Surface per Story

| Story | Endpoints Consumed | Endpoints to NOT Touch | Gotchas |
|-------|-------------------|------------------------|---------|
| US-12 | `GET /v1/orders`, `GET /v1/profiles/{buyer_id}` (optional) | `POST /v1/orders`, `PATCH /v1/orders/:id/status` | Seller sees only their own `items[]` but `total`/`subtotal` reflect the **full order**. Compute seller revenue from `sum(items[].subtotal)`, not `order.total`. |
| US-13 | `PATCH /v1/orders/:id/status` | `POST /v1/orders`, `GET /v1/orders/:id` | Valid transitions are role-scoped. Seller: `pending→confirmed`, `confirmed→shipped`, `shipped→delivered`, `confirmed→cancelled`. `delivered` and `cancelled` are terminal. Invalid transitions return `422 INVALID_STATUS_TRANSITION`. |
| US-14 | `POST /v1/seller-applications`, `GET /v1/seller-applications/me` | `GET /v1/admin/seller-applications`, `PATCH /v1/admin/seller-applications/:id` | `getMine` returns 404 if never applied. 409 on duplicate pending. 422 on validation (`business_name`, `business_description`). |
| US-15 | `GET /v1/admin/seller-applications`, `PATCH /v1/admin/seller-applications/:id` | `POST /v1/seller-applications` | Rejection requires `rejection_reason`. Concurrent reviews return `422 ALREADY_REVIEWED` (NOT `INVALID_STATUS_TRANSITION`). |
| US-16 | `POST /v1/products`, `PATCH /v1/products/:id/publish`, `POST /v1/products/:id/images` | `GET /v1/products`, `PATCH /v1/products/:id/unpublish` | Product must be `draft` before publish. Image upload goes through Supabase Storage `SERVICE_ROLE_KEY` (server-mediated). |
| US-17 | `PATCH /v1/products/:id/unpublish` | `POST /v1/products`, `PATCH /v1/products/:id/publish` | Unpublish is a state transition, not deletion. Seller-only, own products only. |
| US-18 | `GET /v1/admin/reports/sales`, `GET /v1/admin/reports/users`, `GET /v1/admin/reports/products` | Any mutation endpoint | Admin-only. All three reports are read-only. |
| US-19 | `GET /v1/categories`, `POST /v1/admin/categories`, `PATCH /v1/admin/categories/:id`, `DELETE /v1/admin/categories/:id` | Any non-category endpoint | Delete returns error if category has products. |
| US-25 | None (infra / DB migration) | Any code outside `supabase/migrations/` | RLS policies go in `supabase/migrations/` (Supabase DB, port 54322), NOT `src/infrastructure/persistence/migrations/` (App DB, port 5432). |

## References
- [Sprint 05](Sprint-05)
- [Sprint 04 Retrospective](../Artifacts/Retrospectives/Sprint-04-Retrospective)
- [Product Backlog](../Artifacts/Product-Backlog)
- [User Stories](../Artifacts/User-Stories)
- [Members and Roles](../Team/Members-and-Roles)
- [Definition of Done](../Project/Definition-of-Done)
