---
title: SP-16-Containerization
---
# Spike SP-16: Containerization Strategy for Qatu Marketplace

## Objective
Define the containerization strategy for the full Qatu Marketplace stack (frontend, backend, database, message broker) for both development and production. Resolve: multi-stage build structure, base image choices, dev vs prod compose topology, secrets management via `.env`, database and broker network isolation, automatic migrations, and CI/CD image publishing to GHCR.

## Timebox
- Start: 2026-11-02 20:00
- End: 2026-11-02 21:30
- Duration: 90 minutes (parallel to Sprint 5 planning)

## Participants
- Alejandro Botina (@CodeWithBotinaOficial) — DevOps lead, integrator
- Gabriel Mamani (@Gadrilee) — API owner
- Agustin Mounier (@agusmounier) — Client owner
- Leonardo Pitre (@Leotopo) — Reviewer

## Context
The DevOps 4 course (parallel to Software Development 4) mandates containerizing the capstone project. Requirements from the lab PDF:
- Docker Engine (not Docker Desktop) on the dev machine.
- Multi-stage Dockerfile for the backend, with the runtime image not containing build/dev dependencies.
- Images pushed to a container registry (GHCR in our case).
- Same for the frontend.
- A database container (PostgreSQL for us).
- A user-defined Docker network so containers resolve each other by name.
- Configuration via environment variables passed with `-e` (we extend this to `.env` files).

Additionally, the project has these non-negotiables:
- PostgreSQL and RabbitMQ must NOT be reachable from the host in production. Only admin tools (pgAdmin, RabbitMQ Management) can access them, and only in development.
- Migrations must run automatically on `api` startup.
- Production frontend must be served via nginx, not Vite dev server.
- No secrets in images. Everything via `.env`.
- GitHub Actions publishes images to GHCR on release.

## Options Considered

### Option 1 — Single-stage Dockerfiles (rejected)
- One `FROM node:22` for both build and runtime.
- **Why rejected:** build tools and dev dependencies ship in the final image; images are 3–5x larger; attack surface increases; violates lab requirement "no dev libraries in final image."

### Option 2 — Multi-stage Dockerfiles with Alpine base (chosen)
- Backend: `node:22-alpine` for build → `node:22-alpine` for runtime (or `dumb-init` + `node` for signal handling).
- Frontend: `node:22-alpine` build → `nginx:1.27-alpine` runtime.
- **Pros:** small final images, no dev dependencies, predictable CVE surface, aligns with lab requirements.
- **Cons:** slightly longer initial build time (acceptable; cached on subsequent builds).

### Option 3 — Distroless images (rejected)
- `gcr.io/distroless/nodejs22` and `gcr.io/distroless/static` for frontend nginx.
- **Why rejected:** harder to debug in a student environment, no shell for troubleshooting, steep learning curve for the team. Revisit in Phase 3.

### Option 4 — Nginx alternatives (Caddy, Traefik) for prod reverse proxy (rejected)
- **Why rejected:** overkill for a single-service SPA + API. nginx is the canonical Vite production setup, well documented, and matches the team's existing knowledge.

### Option 5 — Docker Hub instead of GHCR (rejected)
- **Why rejected:** requires separate credentials, rate limits on the free tier, and duplication of auth. GHCR uses the existing GitHub identity and integrates natively with GitHub Actions.

## Investigation

### Base image choices
| Service | Build stage | Runtime stage | Image size (approx) |
|---|---|---|---|
| API (Node.js) | `node:26-alpine` | `node:26-alpine` | ~366 MB on disk / ~95 MB compressed |
| Client (Vite) | `node:26-alpine` | `nginx:1.29-alpine` | static build served via nginx |
| PostgreSQL | — | `postgres:17-alpine` | ~230 MB |
| RabbitMQ | — | `rabbitmq:4.1-management-alpine` | ~180 MB |
| pgAdmin (dev only) | — | `dpage/pgadmin4:9` | ~350 MB |

Tags are **pinned** (no `:latest`). Renovate or Dependabot handles updates.

### Layer caching strategy (both repos)
```
COPY package.json pnpm-lock.yaml ./   # ← cached until deps change
RUN pnpm install --frozen-lockfile    # ← cached until deps change
COPY . .                              # ← invalidated on every code change
RUN pnpm build                        # ← only re-runs when source changes
```

### Non-root user
- Backend: `USER node` (UID 1001, pre-existing in `node:26-alpine`).
- Frontend: `USER nginx` (UID 101, pre-existing in `nginx:1.29-alpine`).
- No custom UID needed. No chmod 777 fallbacks.

### Dev vs prod topology
| Concern | Development | Production |
|---|---|---|
| API | `node:26-alpine`, `pnpm dev` on `3000`, source mounted as volume, hot-reload | Multi-stage `node:26-alpine`, `node dist/server.js`, `expose: 3000`, non-root |
| Client | `node:26-alpine`, Vite on `5173`, source mounted | `nginx:1.29-alpine` exposing `8080`, serves the SPA and proxies `/v1/` to `api:3000` |
| Postgres | `postgres:17-alpine`, `expose: 5432`, pgAdmin via separate dev-tools compose | `postgres:17-alpine`, `expose: 5432` only (internal), no host mapping |
| RabbitMQ | `rabbitmq:4.1-management-alpine`, expose `5672` (and dev management UI on `15672`) | `rabbitmq:4.1-management-alpine`, `expose: 5672` only; management UI not exposed |
| pgAdmin | Optional `dpage/pgadmin4:9`, `8080` in dev-tools only | Not deployed |
| Migrations | Manual (`pnpm db:migrate`) | Automatic via `entrypoint.sh` on `api` container |
| Secrets | `.env` file, mounted | `.env` file via CI/CD secrets, never baked |

### `.env` defaults strategy
Every service reads from a `.env` file. The compose file uses `${VAR:-default}` syntax so a missing variable gets a sensible default:
- `POSTGRES_USER=postgres`, `POSTGRES_DB=qatu`, `POSTGRES_PORT=5432`
- `RABBITMQ_DEFAULT_USER=guest`, `RABBITMQ_DEFAULT_PASS=guest`
- `API_PORT=3000`, `CLIENT_PORT=5173`
- `VITE_API_BASE_URL=http://api:3000/v1` (client → api inside network)
- `SUPABASE_URL=`, `SUPABASE_ANON_KEY=`, `SUPABASE_SERVICE_ROLE_KEY=` (no defaults; required in prod)

A `.env.example` file in each repo lists every variable with its default (or blank for secrets).

### Docker network
Single user-defined bridge network `qatu-net` shared across all services. Containers resolve each other by service name:
- `api` → `postgres:5432`
- `api` → `rabbitmq:5672`
- `client` (dev) → `api:3000`
- `nginx` (prod) → `client:80` and `api:3000`

### Security hardening
- `security_opt: ["no-new-privileges:true"]` on all application containers.
- `cap_drop: ["ALL"]` on nginx and api; add back only `NET_BIND_SERVICE` (nginx) and `CHOWN` (node runtime if needed).
- `read_only: true` on nginx only; the API keeps a writable root for `node_modules/.cache`, `sequelize-cli` temporary files, and log rotation in the MVP.
- `depends_on` with `condition: service_healthy` (Postgres and RabbitMQ healthchecks defined).
- No `privileged: true`.
- No host network mode.

### Migrations automation
The `api` container's `entrypoint.sh` runs:
1. Wait for Postgres (retry loop with healthcheck).
2. `npx sequelize-cli db:migrate`.
3. `exec node dist/server.js`.

This guarantees migrations are always applied before the API accepts traffic. `depends_on` with `condition: service_healthy` handles the Postgres readiness; the retry loop covers transient network blips.

### GHCR pipeline
GitHub Actions workflow `.github/workflows/publish-image.yml` (per repo) triggers on:
- `push: tags: ['v*']` — release tags.
- `workflow_dispatch` — manual.
Builds the multi-stage image, tags it with `ghcr.io/jalau-capstones/qatu-api:${VERSION}` (or `:latest` on default branch), logs in to GHCR with `${{ secrets.GITHUB_TOKEN }}`, and pushes.

### Documentation deliverable
Each repo gets a `.docs/CONTAINERIZATION.md` covering:
- How to build/run in dev.
- How to build/run in prod.
- How to add a new service (compose skeleton + network rules).
- Environment variable reference.
- Debugging (logs, exec, network inspection).

## Supabase Containerization Decision

The original SP-16 assumed Supabase Cloud in production and `npx supabase start` in dev. Post-implementation review (2026-11-03) refined this based on the DevOps 4 lab requirements and the current repository state.

### The problem with "containerize the CLI"

`npx supabase start` spins up ~10 containers (Kong, GoTrue, PostgREST, Realtime, Storage API, imgproxy, Studio, pg-meta, logflare, vector, Edge Runtime) plus its own PostgreSQL. This is not a "service" you containerize — it's a full local-development stack orchestrated by a CLI. Reimplementing it in `docker-compose.yml` is:

1. **Fragile** — Supabase changes internal image versions and env vars between CLI releases.
2. **Redundant** — the CLI is the official, maintained tool.
3. **Overkill** — we only use Auth (GoTrue) + Postgres. We don't use Storage, Realtime, Studio, Edge Functions, or PostgREST (our Express API handles REST).

### The resolution: containerize what we use, not what Supabase ships

The Qatu API only needs two Supabase-provided services:

| Supabase service | Container? | Rationale |
|---|---|---|
| **PostgreSQL** | ✅ Yes — `supabase/postgres:17.x.x` | Has the `auth` schema installed. Replaces `postgres:16-alpine` (which was missing `auth.users` — the `references auth.users(id)` migration would fail on a fresh DB). |
| **GoTrue (Auth)** | ✅ Yes — `supabase/gotrue:v2.x.x` | Handles signup, login, JWT issuance, `auth.users` management. |
| Kong (API gateway) | ❌ No | Our Express API is the only consumer. Direct HTTP to GoTrue. |
| PostgREST | ❌ No | We don't use the auto-generated REST API; Sequelize + Express are our data layer. |
| Studio | ❌ No | Not needed at runtime. Available via `npx supabase start` for debugging. |
| Realtime | ❌ No | Not used by the app. |
| Storage API | ❌ No | Avatar/product images use Supabase Storage **Cloud** (managed). |
| Edge Runtime | ❌ No | No Edge Functions in the app. |

### The 5-container production-adjacent dev topology

| Container | Purpose | Notes |
|---|---|---|
| `api` | Express API (our repo) | `node:26-alpine`, port 3000. |
| `client` | Marketplace frontend | Dev: `node:26-alpine` with Vite on 5173. Prod: `nginx:1.29-alpine` on 8080, serving the SPA and proxying `/v1/` to `api:3000`. |
| `postgres` | Application database | `postgres:17-alpine`, expose 5432. |
| `rabbitmq` | Message broker (ADR-014) | `rabbitmq:4.1-management-alpine`, expose 5672. |
| `pgadmin` (optional, dev only) | Database admin UI | `dpage/pgadmin4:9`, port 8080; dev-tools only. |

This gives us a minimal but production-adjacent topology without recreating the entire Supabase CLI stack.

### Decision

- We do not containerize `npx supabase start` as a full stack.
- We do containerize the database and auth services we actually use.
- The app will point to the Supabase-compatible Postgres instance (`54322` locally via `supabase/config.toml`) when running with Supabase local dev, not to the generic `postgres:16-alpine` service from the old compose file.
- The old `postgres:16-alpine` setup is only acceptable if the app also creates the `auth` schema manually, which the migration history does not guarantee for a clean install. Therefore, the safe default is to align with `supabase/postgres:17.x.x` and a native Supabase auth layer.

### Operational guidance

- Local development: use `npx supabase start` for the Postgres/Auth services, then point the API to the local Supabase DB if needed.
- Production / deployment: use the real Supabase project connection strings and environment variables; do not rely on a plain PostgreSQL container for auth-aware migrations.
- Docker does not replace the supported Supabase CLI for local DB/Auth bootstrap; it complements it by running only the subset of services the app truly needs.

## Findings
1. **Multi-stage Alpine is the correct baseline.** Distroless is more secure but blocks the team from debugging during the capstone.
2. **Nginx is the only prod reverse proxy needed.** Caddy/Traefik add no value at this scale.
3. **Internal-only exposure is non-negotiable.** Postgres on `expose: 5432` (not `ports`), RabbitMQ on `expose: 5672`. pgAdmin and RabbitMQ Management are dev-only, on a separate `dev-tools` compose override.
4. **`.env` with defaults via `${VAR:-default}`** keeps local dev frictionless while making prod strict.
5. **GHCR over Docker Hub** because it eliminates duplicate credentials and integrates with GitHub Actions.
6. **Migrations on startup** via `entrypoint.sh` is the standard for single-instance deployments. If we ever scale horizontally, we'll move to a dedicated migration job (Phase 3).
7. **Non-root user is free** on both Alpine images; no need to create a custom UID.
8. **Client nginx serves as edge proxy.** Consolidating the SPA and `/v1` reverse proxy in one nginx (the client's runtime stage) proved simpler than a separate edge nginx and fully satisfies the demo + production requirements. The 502-on-api-down behavior (via deferred DNS) is a net win for rolling restarts.
9. **Non-root + unprivileged port is free on nginx Alpine.** `USER nginx` (UID 101) plus `listen 8080` (unprivileged) removes the need for `NET_BIND_SERVICE` / `cap_add` without any functional loss in dev or prod. Host port remap (e.g., `CLIENT_PORT=80:8080`) is a `.env` change, not a Dockerfile change.
10. **Deferred DNS in nginx is a one-liner.** `resolver 127.0.0.11 valid=5s;` + `proxy_pass $var$request_uri;` eliminates the "host not found in upstream" startup failure. Worth documenting as the default pattern for any service that reverse-proxies to a sibling container.

## Recommendation
Adopt the implemented multi-stage Alpine Docker setup with:
- `node:26-alpine` for the API runtime.
- `nginx:1.29-alpine` for the client runtime (SPA + `/v1` reverse proxy on port 8080, non-root).
- The `client` Dockerfile mirrors the API's 4-stage pattern (deps → build → development → runtime).
- `postgres:17-alpine` and `rabbitmq:4.1-management-alpine` as pinned base images for the actual Sprint 5 build.
- Two compose files per environment: `docker-compose.yml` (base) + `docker-compose.dev.yml` / `docker-compose.prod.yml` (overrides).
- pgAdmin and RabbitMQ Management UI in a separate `docker-compose.dev-tools.yml`.
- GHCR image names `ghcr.io/jalau-capstones/qatu-api` and `ghcr.io/jalau-capstones/qatu-client`.

## Decision
**Accepted for the MVP implementation.** The original assumptions were corrected to match the actual shipped settings: Node 26, Postgres 17, RabbitMQ 4.1, nginx 1.29, and a deferred `read_only` hardening path for the API. See ADR-016 for the full implementation delta.

## Date
2026-11-05

## Implementation Status
This spike reflects the implementation as shipped in Sprint 5. The full audit trail is preserved in ADR-016, including the measured image-size clarification (`366 MB uncompressed / ~95 MB compressed`), the `read_only` deferral, and the Postgres version delta (`postgres:17-alpine` instead of the earlier `postgres:16-alpine` assumption).

## References
- [ADR-016: Containerization Architecture](../Architecture/ADR/ADR-016-Containerization)
- [ADR-001: Backend Language](../Architecture/ADR/ADR-001-Backend-Language)
- [ADR-002: Database](../Architecture/ADR/ADR-002-Database)
- [ADR-004: Messaging System](../Architecture/ADR/ADR-004-Messaging-System)
- [ADR-007: Frontend Build Tool](../Architecture/ADR/ADR-007-Frontend-Build-Tool)
- DevOps Lab Week 2 (Canvas PDF, deadline 2026-11-08)
- Docker best practices: https://docs.docker.com/develop/develop-images/dockerfile_best-practices/
- Multi-stage builds: https://docs.docker.com/build/building/multi-stage/
- GHCR: https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry
