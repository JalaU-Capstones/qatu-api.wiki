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

## Story Ownership

Owners are **proposed** based on carryover continuity and Sprint 4 experience. They are confirmed at the Sprint Planning ceremony.

| Story ID | Title | Estimate (SP) | Proposed Owner | Continuity From |
|----------|-------|---------------|----------------|-----------------|
| US-03 | Social Login (Frontend) | 5 | @agusmounier | US-03 backend (Sprint 4, merged) |
| US-04 | Profile Management | 3 | @Leotopo | US-04 (Leonardo's story since Sprint 4) |
| US-12 | Seller View Orders | 5 | @Gadrilee | Orders module hand-off (US-11 was Leonardo's) |
| US-13 | Update Order Status | 3 | @Gadrilee | Same module as US-12 |
| US-14 | Apply as Seller | 5 | @agusmounier | Auth/Profile adjacency (form-heavy) |
| US-15 | Approve/Reject Seller Application | 5 | @Leotopo | Admin workflow (distinct from his profile work) |
| US-36 | Containerization (DevOps Lab Week 2) | 8 | @CodeWithBotinaOficial | Repo owner — GitHub Actions / GHCR publishing |

**Rationale for proposed ownership:**
- **Agustín** closes the Auth/Profile epic (US-03) and takes US-14 (seller application form, same form pattern as login/register/profile).
- **Leonardo** keeps US-04 (his original story since Sprint 4) and takes US-15 (admin approval workflow).
- **Gabriel** takes the full Orders seller module (US-12 + US-13) as a continuation of the Orders domain. His US-10 capacity (8 SP) is fully reabsorbed here — no idle capacity.
- **Alejandro** takes US-36 (containerization) because he owns the GitHub organization access required for GHCR publishing, and as Scrum Master/integrator he is the natural owner of the DevOps Lab deliverable.

**Workload distribution:**
- Alejandro: 8 SP (US-36) + Scrum Master duties
- Gabriel: 8 SP (US-12 + US-13)
- Agustín: 10 SP (US-03 + US-14)
- Leonardo: 8 SP (US-04 + US-15)
- **Total committed:** 34 SP

**Capacity reallocation:** Gabriel's 8 SP released by US-10 closing in Sprint 4 are reabsorbed by US-12 + US-13. US-36 (8 SP) is a new addition funded by the containerization mandate from DevOps Lab Week 2.

## Sprint Goal
**Close the remaining authentication and checkout carryover, and deliver the Seller Workflow (EP-05).**

> **Note on capacity:** US-10 (Checkout) was closed in Sprint 4, releasing 8 SP. That capacity now funds the Seller Orders module (US-12 + US-13, Gabriel). US-36 (Containerization, 8 SP) is a **new** work item required by the parallel DevOps 4 course and is assigned to Alejandro (@CodeWithBotinaOficial).

By the end of Sprint 5, the team will have:
- Completed the Profile Management UI (US-04) — including the new OAuth account handling.
- Completed the Social Login frontend integration (US-03).
- Delivered the Seller Management suite (US-12, US-13, US-14, US-15) allowing buyers to apply and admins to approve.

## Carryover from Sprint 4

> **Historical note:** US-10 (Checkout) was planned as carryover but was closed during Sprint 4 Review. It does NOT appear below.

| Story ID | Title | Estimate (SP) | Reason |
|----------|-------|---------------|--------|
| US-03 | Social Login | 5 | Backend merged in Sprint 4; Frontend pending. |
| US-04 | Profile Management | 3 | In development at Sprint 4 close. |

**Total carryover:** 8 SP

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
| Carryover | US-03, US-04 | 8 |
| Seller Workflow | US-12, US-13, US-14, US-15 | 18 |
| Containerization (DevOps Lab Week 2) | US-36 | 8 |
| **Total committed** | | **34 SP** |

> **Capacity note:** 34 SP is above the historical velocity (13–16 SP), driven by the mandatory DevOps Lab Week 2 deliverable (US-36, 8 SP, deadline 2026-11-08). During Sprint Planning the team must acknowledge this and use the drop order if needed: US-03 (Social Login) → US-15 (Admin approval) → US-14 (Apply as Seller). US-36 and US-04 are non-negotiable (external deadline and pre-release security respectively).

## Sub-tasks per Story

Sub-tasks are **implementation-level deliverables**, not velocity items. They help the implementer track progress without inflating the story point estimates.

### US-03 — Social Login (Frontend) [5 SP]

Blocked by: none (backend merged).

- **T-27**: Install `@supabase/supabase-js` in `client/`.
- **T-28**: Create `src/models/api/supabaseClient.js` (persistSession:false, PKCE, detectSessionInUrl:true).
- **T-29**: Add `handleGoogleClick()` to `AuthView` for both `/login` and `/register` (the button exists).
- **T-30**: Create `OAuthCallbackView` at `/auth/callback` (exchanges tokens, sets session, redirects).
- **T-31**: Add `AuthApi.exchangeOAuthTokens()`.
- **T-32**: Unit tests + visual matrix coverage for `/auth/callback` (loading, error, success).

### US-04 — Profile Management [3 SP]

Blocked by: `PATCH /v1/auth/password` backend implementation (new endpoint from Prompt 31).

- **T-33**: Create `ProfileView` and `ProfileViewModel`. Route `/profile`.
- **T-34**: Editable fields: `full_name`, `bio`, `locale`. `PATCH /v1/profiles/me`.
- **T-35**: Avatar upload widget calling `POST /v1/profiles/me/avatar` (multipart).
- **T-36**: Password change form calling `PATCH /v1/auth/password`.
- **T-37**: Handle 422 from password complexity (the corrected example from Prompt 32).
- **T-38**: Unit tests + visual matrix coverage.

### US-12 — Seller View Orders [5 SP]

Blocked by: none (endpoints merged).

- **T-39**: Create `SellerOrdersView` and `SellerOrdersViewModel`. Route `/seller/orders`.
- **T-40**: Reuse `OrdersApi.listOrders()`; compute **seller revenue** from `items[].subtotal` (not from `total` — see contract notes in `orders.yaml`).
- **T-41**: Header link "Mis ventas" for users with `seller` role (guard via `authStore`).
- **T-42**: Status filter (reuse `ORDER_STATUSES` from US-11).
- **T-43**: Empty state ("Aún no tienes ventas").
- **T-44**: Unit tests + visual matrix coverage.

### US-13 — Update Order Status [3 SP]

Blocked by: US-12 (needs the seller orders list to act on).

- **T-45**: Add `OrdersApi.updateOrderStatus(orderId, status)`.
- **T-46**: Status dropdown in `SellerOrdersView` filtered by valid transitions (only `confirmed` from `pending`, only `shipped` from `confirmed`, etc.).
- **T-47**: Terminal states (`delivered`, `cancelled`) disable the dropdown.
- **T-48**: Handle `403 FORBIDDEN` and `422 INVALID_STATUS_TRANSITION` with a toast/notice.
- **T-49**: Unit tests.

### US-14 — Apply as Seller [5 SP]

Blocked by: none (endpoints merged).

- **T-50**: Create `SellerApplicationView` and `SellerApplicationViewModel`. Route `/seller/apply`.
- **T-51**: Form: `business_name`, `business_description`. `POST /v1/seller-applications`.
- **T-52**: Show current status via `GET /v1/seller-applications/me`. Handle 404 (never applied) vs 200 (pending/approved/rejected).
- **T-53**: Handle 409 (duplicate pending application).
- **T-54**: Handle 422 (validation from Prompt 34).
- **T-55**: Unit tests + visual matrix coverage.

### US-15 — Approve/Reject Seller Application [5 SP]

Blocked by: US-14 (needs applications to review).

- **T-56**: Create `AdminSellerApplicationsView` and `AdminSellerApplicationsViewModel`. Route `/admin/seller-applications`.
- **T-57**: Admin role guard (redirect non-admins to `/`).
- **T-58**: List of pending applications via `GET /v1/admin/seller-applications?status=pending`.
- **T-59**: Approve/Reject buttons calling `PATCH /v1/admin/seller-applications/:id`.
- **T-60**: Rejection modal with required `rejection_reason`.
- **T-61**: Handle 422 `ALREADY_REVIEWED` (concurrent admin action).
- **T-62**: Unit tests + visual matrix coverage.

### US-36 — Containerization (DevOps Lab Week 2) [8 SP]

Blocked by: none (all base images are public). Design decisions in [SP-16](../../Methodology/Spikes-and-PoC/SP-16-Containerization) and [ADR-016](../../Architecture/ADR/ADR-016-Containerization).

GitLab issue: [#37](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/-/work_items/37).

- **T-63**: Write `api/Dockerfile` (multi-stage: deps → build → runtime with `node:22-alpine`), `api/.dockerignore`, `api/.env.example`.
- **T-64**: Write `api/docker/entrypoint.sh` (wait for postgres via `pg_isready`, run `npx sequelize-cli db:migrate`, `exec node dist/server.js`).
- **T-65**: Write `client/Dockerfile` (multi-stage: build with `node:22-alpine`, runtime with `nginx:1.27-alpine`), `client/.dockerignore`, `client/nginx/default.conf` (SPA fallback), `client/.env.example`.
- **T-66**: Write `docker-compose.yml` (base: services, networks, volumes) + `docker-compose.dev.yml` (bind mounts, `pnpm dev`, exposed pgAdmin/RabbitMQ mgmt ports).
- **T-67**: Write `docker-compose.prod.yml` (multi-stage images, nginx reverse proxy, migrations auto, `expose`-only for postgres/rabbitmq) + `docker-compose.dev-tools.yml` (pgAdmin on 8080:80).
- **T-68**: Write `.github/workflows/publish-image.yml` in both repos (trigger on `push: tags: ['v*']` + `workflow_dispatch`; GHCR login via `${{ secrets.GITHUB_TOKEN }}`; push to `ghcr.io/jala-university1/qatu-<repo>:<tag>` and `:latest`).
- **T-69**: Write `api/.docs/CONTAINERIZATION.md` and `client/.docs/CONTAINERIZATION.md` (Prerequisites, Environment setup, Dev workflow, Prod workflow, How to add a new service, Debugging, Env var reference).
- **T-70**: Verify dev + prod topologies end-to-end (healthcheck pass, migrations run against empty DB, SPA reachable via nginx, postgres/rabbitmq not reachable from host in prod).
- **T-71**: Verify GHCR workflow with a `v0.1.0-test` tag pushed to a branch; confirm both images pull via `docker pull`.
- **T-72**: PR with the full implementation, linking to SP-16 + ADR-016 + this Sprint-05 page.

**Deliverables** (from the GitLab issue): `api/Dockerfile`, `api/.dockerignore`, `api/docker/entrypoint.sh`, `api/.env.example`, `client/Dockerfile`, `client/.dockerignore`, `client/nginx/default.conf`, `client/.env.example`, `docker-compose.yml`, `docker-compose.dev.yml`, `docker-compose.prod.yml`, `docker-compose.dev-tools.yml`, `.github/workflows/publish-image.yml` (×2), `.docs/CONTAINERIZATION.md` (×2).

## Definition of Ready — Sprint 5

| Story | DoR Met? | Notes |
|-------|----------|-------|
| US-03 | Yes | Backend merged. Contract in `OAuth-Flow.md` + `auth.yaml`. |
| US-04 | Yes (conditional) | `PATCH /v1/auth/password` and `POST /v1/profiles/me/avatar` must be implemented in `api/` before US-04 frontend work begins. |
| US-12 | Yes | `GET /v1/orders` merged. Contract notes in `orders.yaml` clarify seller semantics. |
| US-13 | Yes | `PATCH /v1/orders/:id/status` merged. Valid transitions documented. |
| US-14 | Yes | `POST /v1/seller-applications` and `GET /v1/seller-applications/me` merged. |
| US-15 | Yes | `GET /v1/admin/seller-applications` and `PATCH /v1/admin/seller-applications/:id` merged. |
| US-36 | Yes | SP-16 + ADR-016 merged. GHCR write access confirmed. `.env.example` template ready. Issue #37 created with full AC + DoD. |

**Two conditional DoRs:**
- **US-04**: The password and avatar endpoints are **contract-only** as of 2026-11-02. Their backend implementations are part of the `api/` Sprint 5 work. If they slip, the password change form and avatar upload form must be dropped from US-04 (the profile edit — name, bio, locale — can ship independently via `PATCH /v1/profiles/me`).
- **US-36**: Depends on the `Sprint 5` milestone being created in the `api` and `client` repos (currently missing). If not created by Day 1, tracking will be manual. Base images are public, so no external blocker exists for the actual work.

## Technical Notes & Dependencies
- **OAuth / Account Management:** The decision in ADR-015 means US-04 (Profile) will only handle profile fields, not account linking. No extra UI is needed.
- **US-04 (Profile):** Includes editing `full_name`, `bio`, `locale`, and `avatar_path` via `PATCH /v1/profiles/me`. It ALSO requires a new endpoint `PATCH /v1/auth/password` (see ADR-015 addendum) to handle password changes securely without exposing JWTs to the frontend.
- **Checkout:** Requires backend to be merged. Frontend needs to integrate the `/v1/orders` endpoint and the `?include=product` cart flow.
- **US-14 / US-15:** Requires a new `Admin` view. The team should leverage the `.q-btn` and `.q-glass-panel` design system.
- **US-36 (Containerization):** Non-negotiable deliverable for DevOps Lab Week 2 (deadline 2026-11-08, before the Sprint 5 Review). Design decisions fully specified in SP-16 + ADR-016. No cross-story dependency. Must ship before Sprint 5 Review regardless of other stories' status.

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
- [SP-16: Containerization](Methodology/Spikes-and-PoC/SP-16-Containerization)
- [ADR-016: Containerization](Architecture/ADR/ADR-016-Containerization)
- [GitLab issue #37 — US-36 Containerization](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/-/work_items/37)
