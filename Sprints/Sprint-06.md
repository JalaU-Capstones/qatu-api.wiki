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
- **DevOps Lab Week 3** (#3–#6, 9 SP) — three-network isolation (`front-end`, `back-end`, `qatu-net`), `lb` nginx with TLS 1.2+ termination, HTTP→HTTPS redirect + HSTS, self-signed cert for dev/staging, plus the DevOps wiki page and ADR-017 (already merged). **External deadline 2026-11-15 — 2 days before Sprint Review.**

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

## DevOps Lab Week 3 — Contenerización II

**Due:** 2026-11-15 23:59 UTC-4 (external rubric — non-negotiable). This deadline is **2 days before** the Sprint Review on 2026-11-17.
**Source:** `Laboratorio_Semana_3-Contenerización_II.pdf`
**Tracking project:** [devops/tracking](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking)

| # | Title | Owner | Milestone | SP | Due |
|---|-------|-------|-----------|-----|-----|
| [#3](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/3) | Backend Compose Hardening + back-end network | @Gadrilee | CI for Back End | 2 | 2026-11-15 |
| [#4](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/4) | Frontend LB (nginx) + front-end network | @agusmounier | CI for Front End | 2 | 2026-11-15 |
| [#5](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/5) | Self-signed SSL cert + nginx TLS termination | @Leotopo | CI for Front End | 2 | 2026-11-15 |
| [#6](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/6) | Wiki DevOps page + ADR-017 + full integration test | @CodeWithBotinaOficial | CI for Front End | 3 | 2026-11-15 |

**Dependencies:**
- **#5 (SSL) depends on #4 (lb service + front-end network).** The cert generation script can be written in parallel; the nginx SSL config merge is blocked until #4 is merged.
- **#6 (Wiki + integration test) depends on #3, #4, #5** for the final end-to-end verification pass. The wiki content (`Architecture/DevOps.md` + ADR-017) was already written in commit `94d4357`; only the "integration test" AC remains, blocked on #3/#4/#5.

**Deliverables:**
- `back-end` + `front-end` isolated Docker networks (per ADR-017)
- `lb` nginx service with TLS 1.2+ termination, HTTP→HTTPS redirect, HSTS
- Self-signed cert generation script (dev/staging only, git-ignored certs)
- `Architecture/DevOps.md` + `Architecture/ADR/ADR-018-DevOps-Topology.md` (already merged in `94d4357`)
- Full stack proof: `curl -k https://localhost:8443/v1/products` returns JSON

**References:**
- [Architecture/DevOps](../Architecture/DevOps)
- [ADR-018: DevOps Topology](../Architecture/ADR/ADR-018-DevOps-Topology)
- [SP-16: Containerization](../Methodology/Spikes-and-PoC/SP-16-Containerization)
- [ADR-016: Containerization](../Architecture/ADR/ADR-016-Containerization)

## Sprint Backlog Summary

| Category | Stories | Total SP |
|----------|---------|----------|
| Carryover | US-12, US-13, US-14, US-15 | 18 |
| Seller product CRUD | US-16, US-17 | 7 |
| Admin & reporting | US-18, US-19 | 11 |
| Security (OPTIONAL) | US-25 | 8 |
| DevOps Lab Week 3 | #3, #4, #5, #6 | 9 |
| **Total committed (excl. US-25)** | | **45 SP** |
| **Total incl. optional US-25** | | **53 SP** |

> **Capacity note:** 36 SP committed (or 44 SP max) is significantly above the historical velocity of 13–16 SP. The planning ceremony MUST acknowledge this. The drop order is: US-25 → US-18 → US-19. US-12, US-13, US-14, US-15 (carryover) and US-16 (seller product create) are non-negotiable because they close Sprint 5 debt and unblock buyer-facing catalog.

## Workload Distribution

| Owner | Stories | Committed SP | Max SP (incl. optional) | Extra role |
|-------|---------|--------------|--------------------------|------------|
| @agusmounier | US-14, US-19, DevOps #4 | 10 | 10 | **Scrum Master + Tech Lead** |
| @Gadrilee | US-12, US-13, DevOps #3 | 10 | 18 (+US-25) | — |
| @Leotopo | US-15, US-18, DevOps #5 | 15 | 15 | — |
| @CodeWithBotinaOficial | US-16, US-17, DevOps #6 | 10 | 10 | — |
| **Total** | | **45** | **53** | |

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
- **Team reduction:** Leonardo's departure reduced the effective
  Sprint 6 capacity by ~15 SP. The resulting scope gap is documented
  above (Closure Notes) and the affected stories were reassigned.

### DevOps Lab Week 3 Additions (non-negotiable — external rubric)
- `docker compose -f docker-compose.yml -f docker-compose.prod.yml config` passes in both `api` and `client` repos.
- `https://localhost:8443` serves the SPA via `lb`; `http://localhost:8080` returns `301` to HTTPS.
- `openssl s_client -connect localhost:8443 -tls1_1` **fails** (TLS 1.0/1.1 rejected).
- `openssl s_client -connect localhost:8443 -tls1_2` and `-tls1_3` **succeed**.
- `docker network inspect back-end` shows `api`, `postgres`, `rabbitmq`.
- `docker network inspect front-end` shows `lb`, `client`.
- `curl -k https://localhost:8443/v1/products` returns products JSON (proves `lb → client → api` chain).
- `docker compose down && docker compose up` preserves `postgres_data` and `rabbitmq_data` volumes.
- Screenshots captured for the lab PDF: `docker compose ps`, `docker network inspect` (both), `openssl` output, browser HTTPS warning, curl redirect, curl TLS 1.1 failure.

## Sprint Risk and Impediments

| Risk | Likelihood | Impact | Mitigation | Status |
|------|------------|--------|------------|--------|
| 36 SP committed is 2x+ historical velocity (13–16 SP) | High | High | Drop order: US-25 → US-18 → US-19. Carryover (US-12–US-15) and US-16 are non-negotiable. | Open |
| @Leotopo has the highest committed load (13 SP: US-15 + US-18) | Medium | Medium | US-18 can slip to Sprint 7 if US-15 is not merged by 2026-11-14. | Open |
| US-13 blocked by US-12 (@Gadrilee) | Medium | Medium | Sequential dependency — US-13 starts only after US-12 is merged. Pair programming with @Leotopo (US-11 continuity) on Day 1. | Open |
| US-15 requires US-14 to have test data | Medium | Low | Develop in parallel against seeded fixtures; integration test runs once US-14 merges. | Open |
| US-25 touches RLS (security-critical) | Medium | High | Optional by design. Start only if US-12 + US-13 are merged and verified before 2026-11-14. Requires @CodeWithBotinaOficial review. | Open |
| Sprint Review must demo up to 7 stories in 20 minutes | Medium | Low | Pre-record demos during the sprint. Prioritize: US-14 + US-15 (epic closure), US-16 (new seller), US-12 + US-13 (orders). | Open |
| DevOps Lab Week 3 due 2026-11-15 (external rubric, before Sprint Review) | High | High | `lb` + SSL + network isolation (#3–#5) must merge by 2026-11-15 23:59 UTC-4. #6 integration test runs 2026-11-16. If #3/#4/#5 slip, the lab rubric score drops — non-negotiable. | Open |
| DevOps #5 (SSL) depends on DevOps #4 (lb + front-end network) | Medium | Medium | Cert generation script written in parallel; SSL nginx merge blocked until #4 merges. @Leotopo watches #4 MR. | Open |
| 45 SP committed (~3× historic velocity of 13–16 SP); @Leotopo at 15 SP | High | High | Drop order updated: **US-25 → US-18 → US-19**. If @Leotopo's US-15 + DevOps #5 are not both merged by 2026-11-13, US-18 slips to Sprint 7 with Product Owner approval. | Open |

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
| Format | Demo of completed stories (target: US-12, US-13, US-14, US-15, US-16, US-17, US-19; optional US-18, US-25) **+ DevOps Lab Week 3 stack demo**: `https://localhost:8443` (HTTPS + redirect + network isolation via `docker network inspect back-end front-end`). |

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

## Sprint 6 Closure Notes

### Team changes
- **Leonardo ("@Leotopo") left the team** during Sprint 6 for
  personal reasons. His Sprint 6 commitments (US-15, US-18, DevOps
  issue #5) were redistributed as documented below.
- **Official roster for Sprint 7:** Alejandro Botina
  (@CodeWithBotinaOficial), Agustín Mounier (@agusmounier), Gabriel
  Mamani (@Gadrlee). Team size: 3.

### Carryover closures
All Sprint 5 carryover stories closed in Sprint 6:
- US-12 (Seller View Orders) — merged.
- US-13 (Update Order Status) — merged.
- US-14 (Apply as Seller) — merged by @agusmounier.
- US-15 (Approve or Reject Seller Application) — merged by
  @agusmounier (Leonardo's original story, reassigned after his
  departure).

### DevOps Lab Week 3
All four issues closed:
- #3 (Backend Compose Hardening) — @Gadrlee.
- #4 (Frontend LB) — @agusmounier.
- #5 (SSL cert + TLS termination) — originally @Leotopo, delivered
  by @CodeWithBotinaOficial in addition to his own #6 (double load).
- #6 (Wiki DevOps + ADR-017 + integration test) —
  @CodeWithBotinaOficial.

### Carryover to Sprint 7
- **US-18 (View Reports)** — not completed in S6, carries over to
  S7. New owner: @Gadrlee.
- **US-19 (Manage Categories)** — not completed in S6, carries over
  to S7. New owner: @agusmounier.
- **US-25 (RLS Policies)** — was OPTIONAL stretch in S6, not
  started. Carries over to S7 as a committed story.

## References
- [Sprint 05](Sprint-05)
- [Sprint 04 Retrospective](../Artifacts/Retrospectives/Sprint-04-Retrospective)
- [Product Backlog](../Artifacts/Product-Backlog)
- [User Stories](../Artifacts/User-Stories)
- [Members and Roles](../Team/Members-and-Roles)
- [Definition of Done](../Project/Definition-of-Done)
- [Architecture/DevOps](../Architecture/DevOps)
- [ADR-018: DevOps Topology](../Architecture/ADR/ADR-018-DevOps-Topology)
- [SP-18: Image Delivery URL Strategy](../Methodology/Spikes-and-PoC/SP-18-Image-Delivery-URL-Strategy)
- [ADR-019: Image Delivery URL Strategy](../Architecture/ADR/ADR-019-Image-Delivery-URL-Strategy)
- [SP-19: Supabase Auth Schema Ownership](../Methodology/Spikes-and-PoC/SP-19-Supabase-Schema-Ownership)
- [ADR-020: Database Topology and Schema Ownership](../Architecture/ADR/ADR-020-Database-Topology-and-Schema-Ownership)
- [DevOps Lab Week 3 tracking: #3](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/3) · [#4](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/4) · [#5](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/5) · [#6](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/6)
