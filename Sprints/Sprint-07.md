# Sprint 07

## Status
Ready for Sprint Planning on 2026-11-18.

## Sprint Details
| Field | Value |
|-------|-------|
| Sprint Number | 7 |
| Start Date | 2026-11-18 |
| End Date | 2026-11-25 |
| Duration | 1 week |
| Scrum Master | Gabriel Mamani (@Gadrlee) |
| Tech Lead | Gabriel Mamani (@Gadrlee) |
| Product Owner | Juan Esteves (@juan.esteves.jalauniversity) |
| Ceremony Location | Microsoft Teams |
| Board | Qatu - Kanban (subgroup level) |

## Sprint Goal
**Close the remaining buyer/seller communication + rating stories, ship the reporting surface (US-18 + US-19 carryover), and complete DevOps Lab Week 4. Final planned sprint.**

## Carryover from Sprint 6

| Story ID | Title | Estimate (SP) | Owner | Reason |
|----------|-------|---------------|-------|--------|
| US-18 | View Reports | 8 | @Gadrlee | Not completed in Sprint 6. |
| US-19 | Manage Categories | 3 | @agusmounier | Not completed in Sprint 6. |

**Total carryover:** 11 SP

## New Stories (Sprint 7 Focus)

| Story ID | Title | Estimate (SP) | Priority | Owner |
|----------|-------|---------------|----------|-------|
| US-20 | Rate Product or Seller | 5 | Must | @CodeWithBotinaOficial |
| US-21 | Contact Seller | 5 | Must | @agusmounier |
| US-22 | Reply to Buyer Messages | 5 | Must | @Gadrlee |
| US-23 | Receive Notifications | 5 | Must | @CodeWithBotinaOficial |
| US-25 | Row Level Security Policies | 8 | Must | @Gadrlee |

**Total new committed:** 28 SP

## Non-Functional / DevOps Stories (all-hands)

| Story ID | Title | Estimate (SP) | Owners |
|----------|-------|---------------|--------|
| US-26 | Rate Limiting and Secure Headers | 3 | All 3 |
| US-27 | Performance Tests | 3 | All 3 |
| US-32 | Swagger UI | 3 | All 3 |
| US-33 | Unit Tests | 3 | All 3 |
| US-34 | Integration Tests | 3 | All 3 |

**Note:** The Product Backlog contains US-27 at 5 SP, US-32 at 2 SP, US-33 at 8 SP, and US-34 at 8 SP. This sprint plan uses the Product Owner-specified 3 SP estimates for US-27, US-32, US-33, and US-34 until Sprint Planning refines them.

## DevOps Lab Week 4 — Integración Continua I

**Due:** 2026-11-24 23:59 UTC-4 (external rubric)
**Source:** `Laboratorio-Semana-4-Integración-Contínua-I.pdf`
**Tracking project:** `devops/tracking` (same as Sprint 6)

| # | Title | Owner | Milestone |
|---|-------|-------|-----------|
| #X | Activity 1 — SonarQube + Postgres + Ansible + CI (lint/validate/run) | @Gadrlee | CI for Back End |
| #Y | Activity 2 — Back-End CI refactor (stages + SemVer image tag) | @CodeWithBotinaOficial | CI for Back End |
| #Z | Activity 3 — Front-End CI stages + docs + wiki DevOps | @agusmounier | CI for Front End |
| #W | Team-wide: Release v2.0.0 (both repos) + versioning policy | All 3 | Both milestones |

**Dependencies:**
- **Activity 1** uses the blank project inside `devops/tracking`.
- **Activity 2** targets the `api` repo. Existing `publish:image` job in `.gitlab-ci.yml` already covers "Build Container Image" and "Push Container Image"; the refactor adds Compile, Build, Unit Tests, Coverage stages and converts the tag to SemVer (`v2.0.0` or equivalent).
- **Activity 3** targets the `client` repo and the project wikis. `publish-image.yml` (GitHub Actions) already exists; the pipeline stages and docs must be reviewed and documented.
- **Team-wide** requires: `package.json` version bump 0.1.0 → 2.0.0 in BOTH repos, `release/v2.0.0` branch from `develop`, tag `v2.0.0` on that branch (triggers Docker build), merge to `main`, and a versioning policy section in `Architecture/DevOps.md`.

## Sprint Backlog Summary

| Category | Stories | Total SP |
|----------|---------|----------|
| Carryover | US-18, US-19 | 11 |
| New product stories | US-20, US-21, US-22, US-23, US-25 | 28 |
| DevOps Lab Week 4 | #X, #Y, #Z, #W | ~15 |
| Non-functional stories | US-26, US-27, US-32, US-33, US-34 | 15 |
| **Total committed** | | **~54 SP** |

## Workload Distribution

| Owner | Product stories | SP | DevOps |
|-------|-----------------|-----|--------|
| @CodeWithBotinaOficial | US-20, US-23 | 10 | Activity 2 |
| @agusmounier | US-19, US-21 | 8 | Activity 3 |
| @Gadrlee | US-18, US-22, US-25 | 18 | Activity 1 |
| **Total** | | **36** | |

**Ownership rationale:**
- **@Gadrlee** carries US-18 and US-22 plus the security-critical US-25 RLS work, and owns Activity 1.
- **@agusmounier** closes US-19 and US-21, and owns Activity 3.
- **@CodeWithBotinaOficial** owns US-20 and US-23 and owns Activity 2.
- Non-functional stories and the team-wide release are all-hands.

## Sprint Risk and Impediments

| Risk | Likelihood | Impact | Mitigation | Status |
|------|------------|--------|------------|--------|
| ~54 SP committed is above historical velocity | High | High | Prioritize Must stories, use daily checkpoints, and drop only with Product Owner approval. | Open |
| Reduced team capacity after Leonardo's departure | High | High | Redistribute unfinished and carryover work across the remaining 3 members. | Open |
| Last planned sprint means deferred debt becomes permanent | High | High | Escalate scope risks early and preserve only the final release-critical scope. | Open |
| DevOps Lab Week 4 external deadline precedes or coincides with final review | High | High | Complete CI stages and v2.0.0 release before 2026-11-24 23:59 UTC-4. | Open |

## Definition of Done — Sprint 7

The Definition of Done from Sprint 6 applies unchanged, with these Sprint 7 additions:
- All 4 DevOps Lab Week 4 issues merged and documented in wiki.
- Release v2.0.0 tag exists in both repos and Docker image published to GitLab Container Registry.
- `package.json` in both repos reports `2.0.0`.
- Versioning policy documented in `Architecture/DevOps.md`.

## Ceremonies

### Sprint Planning - 2026-11-18
| Field | Value |
|-------|-------|
| Date | 2026-11-18 |
| Time | TBD |
| Duration | TBD |
| Location | Microsoft Teams |
| Facilitator | Gabriel Mamani (@Gadrlee) |
| Participants | All members + Product Owner |

### Daily Scrums

| Date | Time | Duration | Location |
|------|------|----------|----------|
| 2026-11-19 | TBD | 15 min | Microsoft Teams |
| 2026-11-20 | TBD | 15 min | Microsoft Teams |
| 2026-11-21 | TBD | 15 min | Microsoft Teams |
| 2026-11-22 | TBD | 15 min | Microsoft Teams |
| 2026-11-23 | TBD | 15 min | Microsoft Teams |
| 2026-11-24 | TBD | 15 min | Microsoft Teams |

### Sprint Review - 2026-11-25
| Field | Value |
|-------|-------|
| Date | 2026-11-25 |
| Duration | 20 minutes |
| Location | Microsoft Teams |
| Participants | All members + Product Owner |
| Format | Demo of completed stories and the v2.0.0 DevOps release. |

### Sprint Retrospective - 2026-11-25
| Field | Value |
|-------|-------|
| Date | 2026-11-25 |
| Duration | 20 minutes |
| Location | Microsoft Teams |
| Facilitator | Gabriel Mamani (@Gadrlee) |
| Format | Padlet (Asynchronous) + Team Interaction |

## Contract Surface per Story

| Story | Endpoints Consumed | Endpoints to NOT Touch | Gotchas |
|-------|--------------------|------------------------|---------|
| US-18 | `GET /v1/admin/reports/sales`, `GET /v1/admin/reports/users`, `GET /v1/admin/reports/products` | Any mutation endpoint | Admin-only read surface. |
| US-19 | `GET /v1/categories`, `POST /v1/admin/categories`, `PATCH /v1/admin/categories/:id`, `DELETE /v1/admin/categories/:id` | Any non-category endpoint | Delete must reject categories that have products. |
| US-20 | `POST /v1/ratings`, `GET /v1/products/:id/ratings`, `GET /v1/sellers/:id/ratings` | `/v1/orders/:id/status`, `/v1/products/:id` mutation | Buyer rating endpoints and purchase verification must align with product/seller ownership. |
| US-21 | `GET /v1/conversations`, `POST /v1/conversations`, `GET /v1/conversations/:id/messages`, `POST /v1/conversations/:id/messages` | Other user's conversations | Only buyer/seller participants may access a conversation. |
| US-22 | `GET /v1/conversations/:id/messages`, `POST /v1/conversations/:id/messages` | Buyer-only mutation endpoints | Seller replies require participant authorization. |
| US-23 | `GET /v1/notifications`, `PATCH /v1/notifications/:id/read`, `PATCH /v1/notifications/read-all` | Mutation endpoints for other resources | Notification delivery details beyond the API are TBD — Sprint 7 to add. |
| US-25 | None (infra / DB migration) | Application migration paths outside `supabase/migrations/` | RLS policies belong in Supabase migrations and require cross-tenant integration tests. |
| US-26 | `(endpoint TBD — Sprint 7 to add)` | Existing unrelated endpoints | Applies middleware and security headers to all API routes. |
| US-27 | `(endpoint TBD — Sprint 7 to add)` | Production data mutation | k6 performance scenarios and thresholds need Sprint 7 definition. |
| US-32 | `/api-docs` (Swagger UI) | Any API behavior | OpenAPI specification is in `src/presentation/docs/openapi.yaml`; Swagger serves `/api-docs`. |
| US-33 | `(endpoint TBD — Sprint 7 to add)` | — | Unit-test coverage is implementation-level rather than an API contract. |
| US-34 | `(endpoint TBD — Sprint 7 to add)` | — | Integration-test coverage is implementation-level; Testcontainers interactions need the API contract. |

## Sprint 7 — Actual Status (as of 2026-11-24)

> **Note:** This section documents the **actual delta** from the
> original Sprint 7 plan. The planning tables above remain as the
> historical record of what was committed on 2026-11-18. This section
> captures what actually happened by the end of week 1.

### Delivery extension

The team has decided to extend active delivery from **2026-11-25**
(original Sprint Review) to **2026-12-02** (project closure). The
extension is **NOT for new features** — it is exclusively for bug
fixes, end-to-end testing, visual polish, and closing code-review
pending items. No new scope will be added after **2026-11-29**.

**Rationale (team message):**
> More important than delivering every ticket is ensuring that what
> we have is **functional, secure, and efficient**. When completing
> your remaining tickets, please test the entire system end-to-end —
> how the backend and frontend interact. Do not rush to deliver;
> prioritize **quality over completeness**.

### Story status by category

#### Closed (delivered to `main` via v2.0.0)

| Story | Title | Delivered in | Evidence |
|-------|-------|--------------|----------|
| US-18 | View Reports | v2.0.0 (`develop` at `ce58ea5` → `main`) | Merge `feat/us-18-admin-reports` |

*Note: US-25 (Row Level Security Policies) and US-26 (Rate Limiting and Secure Headers) — verify status with Product Owner.*

#### In code review (MR open, awaiting merge)

| Story | Title | Owner | MR |
|-------|-------|-------|-----|
| US-19 | Manage Categories | @agusmounier | `<paste MR URL>` |
| US-21 | Contact Seller | @agusmounier | `<paste MR URL>` |
| US-33 | Unit Tests | all-hands | `<paste MR URL>` |

#### In progress

| Story | Title | Owner | Notes |
|-------|-------|-------|-------|
| US-27 | Performance Tests | all-hands | k6 scenarios, thresholds pending |
| US-32 | Swagger UI | all-hands | `/api-docs` route — endpoint wired, UI polish pending |
| US-34 | Integration Tests | all-hands | Testcontainers scenarios expanding |

#### To do (not started)

| Story | Title | Owner | Deferral reason |
|-------|-------|-------|-----------------|
| US-20 | Rate Product or Seller | @CodeWithBotinaOficial | Blocked by team-wide refactor (see below) |
| US-22 | Reply to Buyer Messages | @Gadrlee | Owner prioritized RLS + US-18 |
| US-23 | Receive Notifications | @CodeWithBotinaOficial | Blocked by team-wide refactor (see below) |

#### Deferred to extension week (2026-11-25 → 2026-12-02)

| Item | Title | Owner | Note |
|------|-------|-------|------|
| DevOps Lab W4 #A3 | Front-End CI — Stages + Project Docs + Wiki | @agusmounier | Was NOT mandatory in Sprint 7 (optional). Delivered in the extension week. |

### Team-wide refactor (unplanned, high-impact)

**@CodeWithBotinaOficial** dedicated the bulk of Sprint 7 to a
**global end-to-end refactor** of both the `api` and `client` repos,
with the primary focus on the frontend. Scope of the refactor:

- **Cross-repo consistency pass:** searched and aligned patterns
  across presentation, application, and domain layers
- **Visual improvement pass aligned to Figma mockups:** the official
  "final visual" sprint, applying the design system uniformly to
  every page and component (catalog, seller products, cart, checkout,
  auth, profile, admin)
- **Composition-root cleanup:** eliminated duplicate instances,
  unified `authStore` subscription patterns (fix for the infinite
  re-render loop in `FeaturedProductsView`, commit `29b1446`)
- **Extended deadline:** ongoing through **2026-11-29**
- **Trade-off:** US-20 + US-23 (his assigned tickets) were deferred,
  prioritized behind the refactor because the visual + structural
  improvements to the existing system were deemed higher value than
  starting new features on an inconsistent base

### Sprint 7 metrics (as of 2026-11-24)

| Category | Committed | Delivered | In review | In progress | To do | % complete |
|----------|-----------|-----------|-----------|-------------|-------|-----------|
| Product stories | 28 SP (5 stories) | 0 closed end-to-end | 2 (US-19, US-21) | 0 | 3 (US-20, US-22, US-23) | 40% |
| Non-functional | 15 SP (5 stories) | 0 closed | 1 (US-33) | 3 (US-27, US-32, US-34) | 1 (US-26?) | 20% |
| Carryover | 11 SP (2 stories) | 1 closed (US-18) | 1 (US-19) | 0 | 0 | 50% |
| DevOps Lab W4 | 4 issues | 3 merged (#A1, #A2, #W) | 0 | 0 | 1 (#A3) | 75% |

> **Honest status:** The team is prioritizing **quality and integration
> testing** over raw story completion. Most remaining tickets are in
> code review or in progress, and none are blocked by external
> dependencies. The extension through 2026-12-02 provides buffer to
> close them AND run end-to-end verification across the system.

### What still needs to happen (2026-11-25 → 2026-12-02)

- **By 2026-11-29:** close all code-review items (US-19, US-21, US-33)
- **By 2026-11-29:** complete in-progress items (US-27, US-32, US-34)
- **By 2026-11-30:** feature-freeze — no new code unless it's a bug fix
- **By 2026-12-02:** full-system E2E test, security review, final documentation
- **Pre-delivery checklist:**
  - [ ] All merged items pass CI on `main` (backend + frontend)
  - [ ] Manual E2E: buyer → cart → checkout → order → seller delivery
  - [ ] Manual E2E: seller → create product → images → publish → unpublish
  - [ ] Admin: user reports, sales reports, category management
  - [ ] Rate limiting + secure headers active in production config
  - [ ] Swagger UI accessible at `/api-docs`
  - [ ] All 4 DevOps Lab Week 4 issues closed (including #A3)

### Status note for this section

**This table is a live snapshot.** It will be updated daily from
2026-11-25 through 2026-12-02 as items move between columns. Final
version freezes on 2026-12-02 as part of the Project Closure Report
(`Project/Closure-Report.md`).

## References

- [Sprint 06](Sprint-06)
- [Sprint 05 Retrospective](../Artifacts/Retrospectives/Sprint-05-Retrospective)
- [Sprint 06 Retrospective](../Artifacts/Retrospectives/Sprint-06-Retrospective)
- [Product Backlog](../Artifacts/Product-Backlog)
- [US-18 View Reports](../Artifacts/Product-Backlog)
- [US-19 Manage Categories](../Artifacts/Product-Backlog)
- [User Stories](../Artifacts/User-Stories)
- [Members and Roles](../Team/Members-and-Roles)
- [Definition of Done](../Project/Definition-of-Done)
- [Architecture/API Design](../Architecture/API-Design)
- [Architecture/DevOps](../Architecture/DevOps)
- [ADR-020: Database Topology and Schema Ownership](../Architecture/ADR/ADR-020-Database-Topology-and-Schema-Ownership)
