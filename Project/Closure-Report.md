---
title: Project Closure Report
---
# Project Closure Report — Qatu Marketplace

**Team:** Grupo 2 — "CodigoRotosos"
- Alejandro Botina ([@CodeWithBotinaOficial](https://gitlab.com/CodeWithBotinaOficial))
- Agustín Mounier ([@agusmounier](https://gitlab.com/agusmounier))
- Gabriel Mamani ([@Gadrlee](https://gitlab.com/Gadrlee))

**Course:** ES.CSSD-245.GA.T2.26.M2 — Software Development 4 (DevOps 4)
**Institution:** Jala University
**Delivery Date:** 2026-12-02
**Sprint Window:** 7 sprints (2026-10-01 → 2026-11-25)
**Delivery Extension:** 2026-11-25 → 2026-12-02 (testing + polish)

---

## Executive Summary

Qatu Marketplace is a full-stack digital marketplace where sellers
offer products to buyers, built end-to-end by a three-person team
over seven sprints. The system ships as:

- **Backend:** Express 5 + PostgreSQL 17 + RabbitMQ + Supabase Auth/Storage, deployed as a multi-stage Docker image via 6-stage GitLab CI + mirrored GitHub Actions
- **Frontend:** Vanilla JavaScript SPA (no framework) built with Vite 8 + Bulma 1.0, feature-rich MVVM architecture
- **Infrastructure:** Containerized (Docker Compose with three-network isolation per ADR-018), self-signed TLS via nginx LB, structured releases through the `release/v*` workflow
- **Release:** `v2.0.0` published on 2026-11-22 to both GitLab Container Registry (`DEV-2.0.0`, `v2.0.0`, `latest`) and GHCR (`v2.0.0`, `latest`)

The project is delivered under an aggressive scope (7 sprints instead
of the typical 10–12) with an emphasis on **quality over completeness**
for the remaining features. As of 2026-11-24, 9 of 15 in-sprint stories
are either closed, in code review, or in progress; the remaining 3
will be delivered by **2026-12-02** as part of the extension window.

---

## 1. Deliverables Inventory

### 1.1 Backend (`api` repo)

| Component | Status | Reference |
|-----------|--------|-----------|
| Authentication (email/password + OAuth) | ✅ Delivered | ADR-003, ADR-013 |
| Session via HttpOnly cookies + CSRF | ✅ Delivered | ADR-012 |
| Profiles & avatar upload | ✅ Delivered | ADR-010 |
| Seller applications (apply + admin review) | ✅ Delivered | — |
| Seller product CRUD (create, publish, unpublish, edit, delete) | ✅ Delivered | US-16, US-17 |
| Product images (magic-byte validation, 5 max, 5 MB max) | ✅ Delivered | E8 finding, C6b |
| Catalog search (ILIKE + trigram indexes) | ✅ Delivered | US-06 |
| Shopping cart | ✅ Delivered | — |
| Checkout with transactional outbox + RabbitMQ | ✅ Delivered | ADR-014, `CHECKOUT.md` |
| Orders (list, view, status transitions) | ✅ Delivered | ADR-017 |
| Ratings & reviews | 🟡 In code review (US-19 equivalent) | — |
| Conversations & messages | 🟡 In code review (US-21) | — |
| Notifications | ⏳ To do (US-23) | — |
| Admin reports (sales, users, products) | ✅ Delivered | US-18 |
| Row Level Security policies | ✅ Delivered | US-25 |
| Swagger UI (`/api-docs`) | 🟡 In progress (US-32) | — |

### 1.2 Frontend (`client` repo)

| Component | Status |
|-----------|--------|
| Auth flow (register, login, OAuth, logout) | ✅ Delivered |
| Catalog & product detail | ✅ Delivered |
| Shopping cart & checkout | ✅ Delivered |
| Order history & detail | ✅ Delivered |
| Seller product management UI | ✅ Delivered |
| Seller orders dashboard | ✅ Delivered |
| Admin categories & reports UI | ✅ Delivered |
| Profile & avatar upload | ✅ Delivered |
| Design system (tokens + semantic + Bulma overrides) | ✅ Delivered |
| Visual matrix testing (72 screenshots, 12 routes × 2 themes × 3 viewports) | ✅ Delivered |
| End-to-end refactor (visual polish, Figma-aligned) | 🟡 Extension week |

### 1.3 DevOps & Infrastructure

| Component | Status | Reference |
|-----------|--------|-----------|
| Multi-stage Dockerfile (backend + frontend) | ✅ Delivered | ADR-016 |
| Docker Compose (dev + prod) with three-network isolation | ✅ Delivered | ADR-018 |
| Nginx LB with TLS 1.2+/HSTS termination | ✅ Delivered | DevOps Lab W3 |
| 6-stage CI pipeline (compile → build → test → coverage → build-image → push-image) | ✅ Delivered | DevOps Lab W4 #A2 |
| SemVer image tagging (`DEV-X.Y.Z` + `vX.Y.Z` + `latest`) | ✅ Delivered | `DEV-2.0.0` in registry |
| Ansible + SonarQube + Postgres automation | ✅ Delivered | DevOps Lab W4 #A1 |
| Frontend CI stages + docs | 🟡 Extension week | DevOps Lab W4 #A3 |
| Release v2.0.0 to both registries | ✅ Delivered | Pipeline #3100242293 |

### 1.4 Documentation

| Document | Status |
|----------|--------|
| 25 ADRs (Architecture Decision Records) | ✅ Complete |
| 24 Spikes (research documents) | ✅ Complete |
| 7 Sprint documents | ✅ Complete |
| 7 Retrospectives (Sprint 1 through 7) | ✅ Complete |
| Project Overview, Scope, Risks, DoD | ✅ Complete |
| Product Backlog + User Stories + Use Cases | ✅ Complete |
| Technical docs (MIGRATIONS, STORAGE, CHECKOUT, SELLER-PRODUCT-FLOW, CI) | ✅ Complete |
| Visual matrix (72 screenshots) | ✅ Complete |
| API contract (OpenAPI 3.1.0) | ✅ Complete |

---

## 2. Technology Stack

### 2.1 Backend
- **Language:** JavaScript (Node.js v26)
- **Framework:** Express 5
- **ORM:** Sequelize 6 (raw SQL for critical paths)
- **Database:** PostgreSQL 17
- **Auth:** Supabase Auth (JWT + refresh flow)
- **Storage:** Supabase Storage (product images, avatars)
- **Messaging:** RabbitMQ 3 (transactional outbox pattern)
- **Testing:** Vitest + Supertest + Testcontainers
- **Validation:** Joi
- **Logging:** Pino

### 2.2 Frontend
- **Language:** Vanilla JavaScript (ESM)
- **Build:** Vite 8
- **CSS:** Bulma 1.0 + custom design tokens (Figma → Style Dictionary)
- **Testing:** Jasmine Browser Runner + Puppeteer
- **Architecture:** MVVM (View ↔ ViewModel ↔ Model)

### 2.3 DevOps
- **Container runtime:** Docker (multi-stage builds)
- **Orchestration:** Docker Compose (dev + prod profiles)
- **CI (backend + frontend):** GitLab CI (primary) + GitHub Actions (mirror)
- **Container Registry:** GitLab Container Registry + GHCR
- **Reverse proxy:** Nginx (TLS 1.2+/1.3, HSTS)
- **Config management:** Ansible (Week 4 lab)
- **Static analysis:** SonarQube Community

---

## 3. Architectural Decisions

The project maintains **25 Architecture Decision Records** and **24
Spikes** in the wiki. Every infrastructure or architectural choice
is documented before implementation. Key decisions driving this
delivery:

| ADR | Decision | Impact |
|-----|----------|--------|
| ADR-005 | Onion Architecture (domain ← application ← infrastructure ← presentation) | All layers tested independently; no framework leakage into domain |
| ADR-012 | HttpOnly cookies (not Bearer tokens) | Session security; CSRF double-submit defense |
| ADR-016 | Multi-stage Docker builds | Small runtime images (~150 MB), no build tools in production |
| ADR-018 | Three-network isolation (front-end / back-end / qatu-net) | Zero-trust between browser-facing and data tiers |
| ADR-019 | Image URLs resolved at read time (DTOs) | No DB coupling to environment; `PUBLIC_APP_URL` toggle |
| ADR-020 | Single Postgres, two schema owners (Supabase / Sequelize) | Clean ownership; retirement of the `auth` shim |

**Full reference:** [`Architecture/ADR`](../Architecture/ADR)

---

## 4. Release Evidence

### 4.1 v2.0.0 (2026-11-22)

- **Tag commit:** `ec15097`
- **Pipeline:** [#3100242293](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/-/pipelines/3100242293) — all 6 stages green
- **Container Registry:** [4 tags](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/container_registry/12873492) (`DEV-2.0.0`, `v2.0.0`, `latest`, historical `v1.0.0`)
- **Release notes:** [v2.0.0 on GitLab](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/-/releases/v2.0.0)
- **GHCR mirror:** `ghcr.io/jalau-capstones/qatu-api:v2.0.0`

### 4.2 MAJOR bump rationale
v2.0.0 (not v1.1.0) because since v1.0.0 the team shipped **four
breaking infrastructure changes**: ADR-012 (HttpOnly cookies),
ADR-018 (three-network isolation), ADR-019 (image URL strategy),
ADR-020 (DB topology). Per SemVer 2.0.0, breaking changes require a
MAJOR increment. Full policy:
[`Architecture/DevOps#semantic-versioning--release-process`](../Architecture/DevOps#semantic-versioning--release-process).

---

## 5. Remaining Work (post-delivery backlog)

The following items will NOT be delivered by 2026-12-02 and are
explicitly deferred to a hypothetical Sprint 8 (out of planned scope):

| Item | Reason | Reference |
|------|--------|-----------|
| US-20 (Rate Product or Seller) | Deferred behind refactor + extension | — |
| US-22 (Reply to Buyer Messages) | Owner reallocated to RLS + reporting | — |
| US-23 (Receive Notifications) | Deferred behind refactor + extension | — |

These three stories remain in `To do` on the DevOps board and can be
picked up in any post-course continuation of the project.

---

## 6. Lessons Learned

### What worked well
- **Documentation-first discipline:** 25 ADRs + 24 Spikes + 7 sprints
  documented. Every architectural decision has a traceable rationale.
- **Test coverage as a gate:** enforced 80%+ in CI (lines/functions/
  statements), 70%+ branches. No PR merged with failing tests.
- **Infrastructure as code:** Docker Compose + Ansible + GitLab CI
  means any team member can reproduce the full stack in one command.
- **Repeatable release process:** v2.0.0 was the SECOND release
  through the automated pipeline (after v1.0.0). Drift guard, SemVer
  tagging, and dual-registry publication all worked.

### What to improve (carried into future sprints)
- **Sprint capacity realism:** committing 54 SP when historical
  velocity is 13–16 SP is a persistent pattern. Reflected in Sprint 6
  and Sprint 7 retrospectives.
- **Scope creep vs. refactor trade-off:** the unplanned end-to-end
  refactor in Sprint 7 displaced 2 assigned tickets. The value was
  high, but the trade-off should have been explicitly negotiated
  with the Product Owner in Sprint Planning.
- **Feature-freeze discipline:** adding scope in the final sprint of
  a project compresses the testing window. A mid-sprint freeze would
  give more E2E time.

---

## 7. Verifiable Resources

All artifacts can be audited:

| Resource | URL |
|----------|-----|
| **Backend repo** | https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/-/tree/develop |
| **Frontend repo** | https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/client/-/tree/develop |
| **DevOps board** | https://gitlab.com/groups/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/-/boards |
| **DevOps tickets** | https://gitlab.com/groups/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/-/work_items?&state=all |
| **Wiki home** | https://gitlab.com/groups/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/-/wikis |
| **Wiki DevOps** | https://gitlab.com/groups/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/-/wikis/Architecture/DevOps |
| **Container Registry** | https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/container_registry/12873492 |
| **Release v2.0.0** | https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/-/releases/v2.0.0 |
| **Tag pipeline** | https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/-/pipelines/3100242293 |
| **GHCR images** | https://github.com/JalaU-Capstones/qatu-api/pkgs/container/qatu-api |

---

## 8. References

- [Sprint 7](../Sprints/Sprint-07) — full sprint plan + status
- [Sprint 7 Retrospective](../Artifacts/Retrospectives/Sprint-07-Retrospective)
- [Product Backlog](../Artifacts/Product-Backlog)
- [Epics](../Artifacts/Epics)
- [Architecture Overview](../Architecture/Overview)
- [ADR Index](../Architecture/ADR)
- [Spikes Index](../Methodology/Spikes-and-PoC)
- [Definition of Done](../Project/Definition-of-Done)
- [Risk Register](../Project/Risk-Register)
- [Members and Roles](../Team/Members-and-Roles)
