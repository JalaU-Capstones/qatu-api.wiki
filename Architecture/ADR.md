---
title: ADR
---
# Architecture Decision Records (ADR)

## Purpose
An Architecture Decision Record (ADR) captures an important architectural decision, the context in which it was made, and its consequences. ADRs help the team understand why certain choices were made and provide a historical record for future reference.

## Format
Each ADR follows the template below. ADRs are stored as individual pages under `Architecture/ADR`.

## Index of ADRs

| ID | Title | Status | Date |
|----|-------|--------|------|
| ADR-001 | Backend Language | Accepted | 2026-10-03 |
| ADR-002 | Database | Accepted | 2026-10-03 |
| ADR-003 | Authentication Provider | Accepted | 2026-10-03 |
| ADR-004 | Messaging System | Accepted | 2026-10-03 |
| ADR-005 | Backend Architecture | Accepted | 2026-10-03 |
| ADR-006 | Testing Framework | Accepted | 2026-10-03 |
| ADR-007 | Frontend Build Tool | Accepted | 2026-10-03 |
| ADR-008 | CSS Framework | Accepted | 2026-10-08 |
| ADR-009 | Database ID Format | Accepted | 2026-10-09 |
| ADR-010 | Image Storage | Accepted | 2026-10-09 |
| ADR-011 | Session Persistence | Accepted | 2026-10-24 |
| ADR-012 | Auth Session (HttpOnly Cookies) | Accepted | 2026-10-27 |
| ADR-013 | OAuth Social Login | Accepted | 2026-10-31 |
| ADR-014 | Message Broker (RabbitMQ + Transactional Outbox) | Accepted | 2026-10-31 |
| ADR-015 | Account Management | Accepted | 2026-11-02 |
| ADR-016 | Containerization | Accepted | 2026-11-02 |
| ADR-017 | Order Status Transitions and Seller Order Visibility | Accepted | 2026-11-09 |
| ADR-018 | DevOps Topology | Accepted | 2026-11-09 |
| ADR-019 | Image Delivery URL Strategy | Accepted | 2026-11-13 |
| ADR-020 | Database Topology and Schema Ownership | Accepted | 2026-11-13 |
| [ADR-021](ADR/ADR-021-Cache-Strategy) | Cache Strategy | Accepted | 2026-11-18 |
| [ADR-022](ADR/ADR-022-Forgot-Password-Flow) | Forgot Password Flow | Accepted | 2026-11-18 |
| [ADR-023](ADR/ADR-023-Admin-Reports-Frontend-Tooling) | Admin Reports Frontend Tooling | Accepted | 2026-11-18 |
| [ADR-024](ADR/ADR-024-Api-Key-Authentication) | API Key Authentication | Accepted | 2026-11-18 |
| [ADR-025](ADR/ADR-025-Cloud-Deployment-With-Ansible) | Cloud Deployment with Ansible | Accepted | 2026-11-18 |
| [ADR-026](ADR/ADR-026-Environment-Variable-Management) | Environment Variable Management | Accepted | 2026-11-24 |
| [ADR-027](ADR/ADR-027-Deployment-Architecture) | Deployment Architecture | Accepted | 2026-11-24 |
| [ADR-028](ADR/ADR-028-Quality-Gates-And-Release-Versioning) | Quality Gates and Release Versioning | Accepted | 2026-11-24 |
| [ADR-029](ADR/ADR-029-Ansible-Deployment-Strategy) | Ansible Deployment Strategy | Accepted | 2026-11-24 |
| [ADR-030](ADR/ADR-030-Time-Zone-Handling) | Time Zone Handling | Accepted | 2026-11-29 |
| [ADR-031](ADR/ADR-031-Audit-Logging) | Audit Logging | Accepted | 2026-11-29 |
| [ADR-032](ADR/ADR-032-Dual-CI-Architecture) | Dual-CI Architecture | Accepted | 2026-12-02 |
| [ADR-033](ADR/ADR-033-CD-Pipeline-And-LTS-Tagging) | CD Pipeline and LTS Tagging | Accepted | 2026-12-02 |
| [ADR-034](ADR/ADR-034-Production-Deployment) | Production Deployment & Data Provisioning | Accepted | 2026-12-02 |
| [ADR-035](ADR/ADR-035-Frontend-Runtime-Configuration) | Frontend Runtime Configuration | Accepted | 2026-12-02 |
| [ADR-036](ADR/ADR-036-Lab-7-Blue-Green-Deployment) | Lab 7 Blue/Green Deployment | Proposed | 2026-12-08 |

## ADR Template

```markdown
# ADR-XXX: [Title]

## Status
[Proposed | Accepted | Rejected | Superseded by ADR-YYY]

## Date
YYYY-MM-DD

## Context
What is the issue that we are seeing that is motivating this decision or change?

## Decision
What is the change that we are actually proposing or have agreed to implement?

## Consequences
What becomes easier or more difficult to do because of this change?

## Alternatives Considered
What other options were evaluated?

## References
Links to spikes, PoCs, documentation, or other relevant material.
```

## Notes
- The status of each ADR must be updated as decisions are made.
- When an ADR is superseded, a new ADR must be created and the old one marked as superseded.
- All ADRs must be linked from the relevant spike documentation.

## Accepted ADRs Summary

### ADR-001: Backend Language
The team adopts JavaScript with Node.js and Express.js. C# was rejected due to a steeper learning curve and misalignment with the frontend language. The unified JavaScript stack supports rapid iteration for weekly sprints. ESLint, Prettier, and tests compensate for the absence of static types.

### ADR-002: Database
The team adopts PostgreSQL with JSONB columns for semi-structured data. MongoDB was rejected due to application-level referential integrity, transaction limits, and the SSPL license. PostgreSQL naturally fits the relational domain of users, products, orders, payments, and inventory. Sequelize is used as the ORM.

### ADR-003: Authentication Provider
The team adopts Supabase Auth. Firebase was rejected due to misalignment with PostgreSQL, a separate rule system, and greater vendor lock-in. Supabase Auth integrates natively with PostgreSQL Row Level Security, issues standard JWTs, offers 50,000 free monthly active users, and provides predictable pricing.

### ADR-004: Messaging System
The team adopts RabbitMQ. Kafka was rejected due to excessive complexity for the project scope. Redis Pub/Sub was rejected due to lack of persistence; Redis Streams is a secondary alternative only. RabbitMQ provides work queues, notifications, asynchronous events, flexible routing, native priority queues, message persistence, and a built-in management interface.

### ADR-005: Backend Architecture
The team adopts Onion Architecture. Clean Architecture and Hexagonal Architecture were considered but rejected due to lack of team experience and additional conceptual overhead. Onion Architecture is functionally equivalent to Clean Architecture, and all team members have prior experience with it, eliminating learning curve risk.

### ADR-006: Testing Framework
The team adopts Vitest + Supertest for backend unit and integration testing, Jasmine for frontend unit testing, Testcontainers for integration with PostgreSQL and RabbitMQ, and k6 for performance testing. Jest and Mocha were considered but rejected due to slower ESM support and configuration overhead. Playwright can be added later for end-to-end testing if needed.

### ADR-007: Frontend Build Tool
The team adopts Vite. Webpack 5 was rejected due to slow development server startup and high configuration complexity. esbuild standalone was rejected due to lack of a built-in development server and HMR. Parcel was rejected due to smaller ecosystem and less relevance in 2026. Vite provides instant development server startup, near-instant HMR, first-class Vanilla JavaScript support, and excellent production builds.

### ADR-008: CSS Framework
The team adopts Bulma CSS. Tailwind CSS was rejected due to PostCSS configuration overhead and lack of pre-built components. Bootstrap 5 was rejected due to unnecessary JavaScript components and larger bundle size. Plain CSS was rejected due to high development effort. Bulma is pure CSS with no JavaScript, aligns perfectly with Vanilla JS and MVVM, provides a comprehensive component library, supports responsive design, and offers Sass and CSS variable customization including native dark mode.

### ADR-009: Database ID Format
The team adopts UUID v4 with `gen_random_uuid()` for all tables. UUID v7 was deferred due to the `pg_uuidv7` extension dependency. BIGINT was rejected for incompatibility with `auth.uid()` and enumeration risk. ULID was rejected due to third-party extension dependency. UUID v4 is natively compatible with Supabase Auth and RLS, requires no additional extensions, and provides a migration path to UUID v7 if performance requires it.

### ADR-010: Image Storage
The team adopts Supabase Storage with two public buckets (`avatars` and `product-images`). JPEG, PNG, and WebP are accepted for upload; WebP and AVIF are served via Supabase image transformation. Uploads are server-mediated via the Express API using the `SERVICE_ROLE_KEY`. RLS policies enforce owner-based write access for avatars and seller-based write access for product images. The database stores image paths, not full URLs.

### ADR-011: Session Persistence
The team adopts client-side `localStorage` persistence under the key `qatu.auth.session` for the MVP release. Cookies with `httpOnly`, `sessionStorage`, Supabase browser SDK, and server rehydration via `GET /v1/auth/me` were considered but rejected or deferred due to UX limitations, backend scope constraints in Sprint 3, and missing backend endpoints. Synchronous bootstrapping in `main.js` rehydrates `AuthStore` on load, preserving user profiles and roles across page reloads. A logout flow in `HeaderView` enables explicit session termination.

### ADR-012: Auth Session (HttpOnly Cookies)
The team migrates the auth session from `localStorage` bearer tokens to HttpOnly cookies set by the backend. Login and register endpoints set `access_token` and `refresh_token` cookies with `HttpOnly; Secure; SameSite=Strict`. New endpoints `GET /v1/auth/me`, `POST /v1/auth/logout`, and `POST /v1/auth/refresh` complete the flow. CSRF is mitigated with a double-submit cookie pattern. This supersedes the MVP decision in ADR-011 and closes the XSS token-exposure gap.

### ADR-015: Account Management
The team adopts Supabase's automatic identity linking for matching verified email addresses and excludes manual account linking from the MVP. `auth.users` is the single source of truth. Supabase may link identities with matching verified email addresses to the same user, so the `handle_new_user` trigger only runs on the initial `INSERT` and linked identities share one `profiles` row. Linking does not create a password credential for a Google-only account. Profile Management (US-04) covers editing profile fields, not account linking.

### ADR-016: Containerization
The team adopts multi-stage Alpine Dockerfiles, `.env`-driven configuration with defaults, a split compose topology (base + dev/prod overrides), and GHCR-based image publishing. PostgreSQL and RabbitMQ are internal-only in production (`expose`, not `ports`); pgAdmin and RabbitMQ Management are dev-only. Migrations run on `api` startup via `entrypoint.sh`. All app containers run non-root with `security_opt: no-new-privileges`, `cap_drop: ALL`, and `read_only: true` where applicable.

### ADR-018: DevOps Topology
The team adopts a three-network topology (`front-end` for `lb` + `client`, `back-end` for `api` + `postgres` + `rabbitmq`, `qatu-net` as a cross-repo bridge between `client` and `api`), an `lb` nginx service terminating TLS, a self-signed certificate for dev/staging (CN = local LAN IP, generated via `client/scripts/generate-dev-certs.sh`), HTTP→HTTPS redirect with HSTS, and TLS 1.2+ enforcement. This complements ADR-016 (base containerization) by adding tiered isolation and a single policy point for public traffic. Production replaces the self-signed cert with a CA-signed one without changing the `lb` config.

### ADR-019: Image Delivery URL Strategy
The team adopts a client-side nginx reverse proxy (Option A) to serve image URLs from the SPA origin (`{PUBLIC_APP_URL}/{bucket}/{path}`) instead of the Supabase Storage host. The rollout is phased and gated by the `PUBLIC_APP_URL` environment variable: empty (default) preserves the current Supabase URLs; set switches to the SPA-origin scheme. Phase 1 (backend mechanism + env toggle) ships with US-16 backend; Phase 2 (frontend nginx proxy) ships with US-16 frontend; Phase 3 (CDN offload) is future work. No database migration is needed because only paths are stored. This complements ADR-010 (Supabase Storage) and ADR-018 (DevOps topology).

### ADR-020: Database Topology and Schema Ownership
The team adopts one Postgres database per environment with two schema owners: Supabase owns `auth.*` and `storage.*` (touched only by `supabase/migrations/*.sql` and `supabase/seed.sql`); Sequelize owns `public.*` (touched only by Sequelize migrations and seeders). Cross-schema interaction is limited to FK (`public.profiles.id → auth.users.id`), read-only use of `auth.uid()`/`auth.jwt()` in RLS policies on `public.*`, and exactly one trigger (`handle_new_user`) installed by Supabase migrations and guarded to no-op if `public.profiles` is absent. The `auth` schema shim in `20261010000001-enable-pgcrypto.js` is retired; the default `DATABASE_URL` moves to Modo A (`host.docker.internal:54322`); `supabase/seed.sql` seeds `auth.users` and a new Sequelize seeder provisions their profiles and roles. Bootstrap order (`supabase db reset` → `pnpm db:migrate` → `pnpm db:seed:all`) becomes canonical. This supersedes the implicit "shim" pattern in the current migrations.

### ADR-021: Cache Strategy
The team adopts short-lived HTTP caching only for explicitly public, non-personalized catalog and category GET responses. Authenticated or personalized responses are private or uncached; admin reports, auth/session state, mutations, checkout, orders, payments, and inventory availability are not cached in the MVP. Redis and in-process application caches are deferred until measured load and an invalidation design justify them. Based on SP-20.

### ADR-022: Forgot Password Flow
The team adopts backend-mediated Supabase Auth recovery with an exact allowlisted callback, one-time and expiring recovery credentials, generic request responses, and backend-managed HttpOnly session cookies. Recovery credentials are not stored in browser storage or logs; password update is CSRF-protected and distinct from the ordinary current-password flow. Based on SP-21 and consistent with ADR-012.

### ADR-023: Admin Reports Frontend Tooling
The team adopts Vanilla JS report views with semantic tables, summary cards, and simple native CSS/SVG visual summaries. No dashboard framework or charting dependency is added for US-18; existing `.q-btn`, `.q-glass-panel`, and design tokens remain the visual standard. Based on SP-22.

### ADR-024: API Key Authentication
The team adopts high-entropy, scoped API keys as a separate future machine-to-machine principal, gated by a concrete integration use case. Keys are shown once, stored as cryptographic digests, accepted only in a redacted `X-API-Key` header, and subject to scopes, per-key/IP limits, rotation, revocation, audit, endpoint authorization, and RLS. No admin, personal, order, payment, or mutation access is granted by default. Based on SP-23 and complementary to ADR-012.

### ADR-025: Cloud Deployment with Ansible
The team adopts Ansible to configure and deploy the existing containerized Qatu topology onto an authorized Ubuntu LTS VM. Cloud provisioning remains conditional on account permissions. Playbooks use apt-based Docker installation, protected secrets, health checks, persistent-data safeguards, TLS and ingress gates, immutable release images, and rollback to the prior known-good image. Based on SP-24 and aligned with ADR-016, ADR-018, and DevOps Lab Week 4 issues #7–#10.

### ADR-026: Environment Variable Management
The team adopts a hybrid environment variable and secrets management strategy utilizing Ansible Vault for host deployment (`group_vars/all/vault.yml` decrypted to `/opt/qatu/.env` with mode `0600`), GitLab CI/CD masked/protected variables for pipelines, and `.env.example` templates for local development. Naming conventions enforce `QATU_*` for backend configuration, `SONAR_*` for quality analysis, `vault_*` for encrypted variables, and `VITE_*` for public client build-time variables. Based on SP-25.

### ADR-027: Deployment Architecture
The team adopts a containerized nginx `lb` reverse proxy attached to a shared external `qatu-edge` Docker network, terminating TLS with university CA certificates at `/opt/qatu/certs/` (mode `0640`, `root:qatu`) and publishing only host ports 80 and 443. SonarQube is integrated via path-based routing at `${SONAR_BASE_URL}/sonar/` using `SONAR_WEB_CONTEXT=/sonar`. The `lb` proxies `/v1/*` to `client:8080`, which proxies to `api:3000` across `qatu-net`, keeping backend and database tiers isolated. Based on SP-26.

### ADR-028: Quality Gates and Release Versioning
The team adopts a single custom "Qatu Way" Quality Gate shared across backend and frontend (mandating 80% line coverage for new and overall code, A-grade ratings, 100% security hotspot review, and <= 3% duplication) with "Previous Version" as the New Code baseline. Release versions advance via an asymmetric bump to Backend `v2.1.0` (MINOR) and Frontend `v2.0.0` (MAJOR), standardizing tag publication (`DEV-X.Y.Z`, `vX.Y.Z`, `latest`) and CI execution via `sonar-scanner-cli:11`. Based on SP-27.

### ADR-029: Ansible Deployment Strategy
The team adopts a modular 7-role Ansible architecture (`common`, `docker`, `reverse-proxy`, `sonarqube`, `qatu-rabbitmq`, `qatu-api`, `qatu-client`) orchestrating target-side Docker Compose deployments driven from operator workstations. Secrets and university CA certificates are encrypted via Ansible Vault and deployed with strict permissions (`0600` and `0640`). Playbooks enforce mandatory quality gate pre-flight verification, healthcheck gating, zero-changed-task idempotency, production linting profiles, and dual rollback procedures. Based on SP-28 and refining ADR-025.

### ADR-030: Time Zone Handling
The team preserves timestamps as UTC instants and returns ISO-8601 UTC strings with a `Z` suffix from APIs. The web client formats values with a shared formatter using the user's valid profile locale (or browser locale, then `en`) and explicit IANA time zone (or browser-resolved zone, then `UTC`). Locale does not imply a time zone; invalid preferences fall back safely, and daylight-saving behavior follows IANA rules. Based on SP-29.

### ADR-031: Audit Logging
The team adopts a dual-sink audit design: transactional, append-only database records are authoritative, with sanitized structured JSON Lines mirrored to a rotated file stream. An explicit event allowlist captures security-, state-, and admin-sensitive events while excluding health checks, static assets, routine reads and polling, and high-frequency telemetry. Audit queries and exports require the server-verified `admin` role; authenticated non-admins receive `403 Forbidden`. Passwords, tokens, cookies, authorization headers, raw secrets, and raw payloads are never logged. Based on SP-30.

### ADR-032: Dual-CI Architecture
GitHub Actions and GitLab CI validate the same source SHA with equivalent lint, test, build, and quality-gate behavior. Secrets and Vault passwords are independent per provider. The mechanical DEV-to-LTS retag may use one provider only under the documented provider-outage exception.

### ADR-033: CD Pipeline and LTS Tagging
The team publishes immutable DEV, SemVer, and latest tags, deploys DEV for acceptance, and promotes only the exact accepted image digest to LTS in GHCR and the GitLab Container Registry. Production consumes only LTS tags.

### ADR-034: Production Deployment
Production uses a separate Supabase Cloud project, Ansible inventory, and Vault. API startup performs migrations, production seeders are allowlisted, sample data is prohibited, and the first Admin is created through a protected bootstrap script.

### ADR-035: Frontend Runtime Configuration
The immutable frontend reads public runtime values from `/config.js`, generated safely by the nginx entrypoint at container startup. The file is never cached and never receives privileged credentials.

### ADR-036: Lab 7 Blue/Green Deployment
Development uses Recreate. Production deployment maintains inactive and active API/client slots and switches traffic only after migration and smoke verification. This is the implementation backlog for the explicit Blue/Green requirement.
