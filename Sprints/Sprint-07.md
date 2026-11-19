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
