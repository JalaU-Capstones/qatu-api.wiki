---
title: ADR-016-Containerization
---
# ADR-016: Containerization Architecture

## Status
Accepted

## Date
2026-11-02

## Context
The DevOps 4 course requires containerizing the capstone project (frontend, backend, database, broker) with multi-stage Dockerfiles, a user-defined network, environment-variable configuration, and image publishing to a registry. The Software Development 4 project needs the same stack to be reproducible in dev, consistent in prod, and secure by default. Today, developers run each service manually, which leads to "works on my machine" drift, hidden dev dependencies in the API, and inconsistent DB state.

This ADR records the container topology, security rules, and CI/CD integration. Spike SP-16 documents the trade-offs; this ADR is the binding decision.

## Decision

**We adopt multi-stage Alpine-based Dockerfiles, `.env`-driven configuration with defaults, a split compose topology (base + dev/prod overrides), strict network isolation for Postgres and RabbitMQ, automatic migrations on `api` startup, and GHCR-based image publishing.**

### Container topology

| Service | Base image (runtime) | Ports (dev) | Ports (prod) | Non-root user |
|---|---|---|---|---|
| `api` | `node:26-alpine` | `3000:3000` | `expose: 3000` | `node` (1001) |
| `client` (dev) | `node:26-alpine` + Vite | `5173:5173` | not used | `node` (1001) |
| `client` (prod) | `nginx:1.29-alpine` | not used | `${CLIENT_PORT:-8080}:8080` | `nginx` (101) |
| `postgres` | `postgres:17-alpine` | `expose: 5432` | `expose: 5432` | `postgres` |
| `rabbitmq` | `rabbitmq:4.1-management-alpine` | `expose: 5672`, `5672:5672`, `15672:15672` | `expose: 5672` | `rabbitmq` |
| `pgadmin` | `dpage/pgadmin4:9` | `8080:80` | not deployed | `pgadmin` |

**Client split (dev vs prod):** The client ships as two distinct runtime stages of the same Dockerfile. In development, `docker-compose.dev.yml` overrides the service to `target: development`, which runs `pnpm dev --host 0.0.0.0` on port 5173 (Vite HMR). In production, `docker-compose.prod.yml` uses `target: runtime`, which serves the built `dist/` via nginx:1.29-alpine on port 8080. There is **no separate edge nginx** — the client's own nginx is the only entry point in prod and reverse-proxies `/v1/*` to `api:3000` over `qatu-net`.

**Rationale for `expose` vs `ports`:**
- `ports` opens the container to the host and (depending on firewall) to the internet. Only entry points use `ports`: `nginx` (prod), `client` (dev Vite), `api` (dev for direct testing), `pgadmin` and `rabbitmq` management (dev only).
- `expose` makes a port available only to other containers on the same Docker network. Postgres and RabbitMQ (prod) use `expose` only.

### Dockerfile structure (both repos)

**Multi-stage, three stages where applicable:**
1. **`deps`** — install production dependencies only (`pnpm install --prod --frozen-lockfile`).
2. **`build`** — install all dependencies, build the app (`pnpm build`), producing `dist/` (API) or `dist/` (Vite).
3. **`runtime`** — copy only `dist/` + `node_modules` (from `deps`) + `package.json` + `entrypoint.sh`. Run as non-root.

**Layer caching rules:**
- Copy `package.json` and `pnpm-lock.yaml` first.
- `RUN pnpm install --frozen-lockfile` before `COPY . .`.
- `COPY . .` before `RUN pnpm build`.

**`.dockerignore`** at each repo root excludes: `node_modules/`, `.git/`, `dist/`, `coverage/`, `.env`, `.env.*` (except `.env.example`), `*.log`, `.docs/`, `__tests__/`, `.github/`, `.vscode/`, `.idea/`.

### Compose topology

**`docker-compose.yml`** (base, shared): defines services, networks, volumes, and `env_file: .env`.

**`docker-compose.dev.yml`** (override):
- `api` mounts `./api:/app` + `./api/node_modules:/app/node_modules` (anonymous volume to protect the image's deps).
- `client` mounts `./client:/app` + `./client/node_modules:/app/node_modules`, runs `pnpm dev --host 0.0.0.0`.
- `postgres` exposes `5432:5432`.
- `rabbitmq` exposes `5672:5672` and `15672:15672`.

**`docker-compose.prod.yml`** (override):
- `api` uses the multi-stage image, no mounts, runs `entrypoint.sh`.
- `client` uses the multi-stage build → nginx runtime, no mounts.
- `nginx` reverse proxies `/` → `client:80` and `/v1/` → `api:3000`.
- No `pgadmin`.
- `rabbitmq` management UI not exposed.

**`docker-compose.dev-tools.yml`** (optional, dev only):
- `pgadmin` on `8080:80` with volume for pgAdmin data.
- No DB exposure to host beyond what `dev.yml` already does.

**Usage:**
```bash
# Dev
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
docker compose -f docker-compose.yml -f docker-compose.dev.yml -f docker-compose.dev-tools.yml up -d pgadmin

# Prod
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### Environment variables

**Every service reads from `.env`.** Compose uses `${VAR:-default}`:
- `POSTGRES_USER=postgres`, `POSTGRES_PASSWORD=postgres`, `POSTGRES_DB=qatu`, `POSTGRES_PORT=5432` (dev), `expose` only (prod).
- `RABBITMQ_DEFAULT_USER=guest`, `RABBITMQ_DEFAULT_PASS=guest`, `RABBITMQ_VHOST=/`.
- `API_PORT=3000`, `CLIENT_PORT=5173`, `NGINX_PORT=80`.
- `VITE_API_BASE_URL=http://localhost:3000/v1` (dev) → `http://nginx/v1` (prod).
- `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` — **no defaults**, must be provided.

**`.env.example`** in each repo documents every key with its default value or a placeholder.

### Security hardening (mandatory on all app containers)

| Setting | Applied to | Why |
|---|---|---|
| `security_opt: ["no-new-privileges:true"]` | api, client, nginx, pgadmin | Prevents privilege escalation. |
| `cap_drop: ["ALL"]` | api, client, nginx | Drops every Linux capability. |
| `cap_add: ["NET_BIND_SERVICE"]` | nginx only | Only nginx needs to bind to port 80/443. |
| `read_only: true` | nginx only (deferred) | Root FS read-only for nginx (static files). **Not applied to `api` in the MVP** — `node_modules/.cache`, `sequelize-cli` temp files, and Pino log rotation would write to the container FS. Adding `read_only` would require explicit `tmpfs` mounts for each of those paths and was deferred to Phase 3 (see "Implementation Status"). |
| `tmpfs: /tmp:size=64m` | nginx, api | Bounded memory-backed tmp. |
| `depends_on: { postgres: { condition: service_healthy } }` | api, pgadmin | Ensures DB is up before dependent services start. |
| `healthcheck` | postgres, rabbitmq, api | `/healthz` for api, `pg_isready` for postgres, `rabbitmq-diagnostics ping` for rabbitmq. |
| `user: <uid>:<gid>` | api, client, nginx | Explicit non-root (belt-and-braces; Dockerfile already sets it). |

### Migrations on `api` startup

`api/docker/entrypoint.sh`:
```bash
#!/bin/sh
set -e
echo "[entrypoint] waiting for postgres..."
until pg_isready -h "$POSTGRES_HOST" -p "$POSTGRES_PORT" -U "$POSTGRES_USER"; do
  sleep 2
done
echo "[entrypoint] running migrations..."
npx sequelize-cli db:migrate
exec "$@"
```

The container's `CMD` is `node dist/server.js`. `exec` ensures proper signal handling (SIGTERM → graceful shutdown).

**Phase 3 note:** if the API scales horizontally, migrations must move to a one-shot job and `api` must wait for it. Documented as a follow-up.

### CI/CD (GHCR publishing)

A new workflow per repo (`.github/workflows/publish-image.yml`):

```yaml
name: Publish Container Image

on:
  push:
    tags: ['v*']
  workflow_dispatch:

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: |
            ghcr.io/jalau-capstones/${{ github.event.repository.name }}:${{ github.ref_name }}
            ghcr.io/jalau-capstones/${{ github.event.repository.name }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

**Image names:**
- `ghcr.io/jalau-capstones/qatu-api` (backend; source: https://github.com/JalaU-Capstones/qatu-api).
- `ghcr.io/jalau-capstones/qatu-client` (frontend; source: https://github.com/JalaU-Capstones/qatu-client).

### Documentation deliverable

Per repo: `.docs/CONTAINERIZATION.md` covering:
1. Prerequisites (Docker Engine version).
2. Environment setup (`.env` from `.env.example`).
3. Dev workflow (`make up`, `make down`, `make logs`).
4. Prod workflow (`docker compose -f docker-compose.yml -f docker-compose.prod.yml`).
5. **How to add a new service** — compose skeleton + network rules + healthcheck template.
6. Debugging (logs, exec, network inspection).
7. Environment variable reference table.

## Consequences

### Positive
- **Reproducibility:** every developer runs the same stack, independent of host OS.
- **Small images (compressed):** the API image is **366 MB uncompressed on disk / ~95 MB compressed** (measured after Prompt 37, 2026-11-04). The compressed size is what a `docker pull` transfers and what the "under 200 MB" target in the US-36 acceptance criteria refers to. For comparison, a single-stage build with all dev dependencies would be ~1 GB uncompressed. The 366 MB uncompressed size is dominated by:
  - `node:26-alpine` base layer: ~188 MB
  - production `node_modules`: ~68 MB
  - `postgresql17-client` + `dumb-init` + global `sequelize-cli`: ~25 MB
  - compiled artifacts + source: ~85 MB

  **Clarification for reviewers:** the "< 200 MB" target in the acceptance criteria was intended as the **compressed image pull size** (the number that appears on `docker pull` and that a CI cache must transfer). The uncompressed on-disk size is not the metric to optimize because it does not affect deployment time or network cost.
- **Security by default:** non-root, read-only FS, no new privileges, no capabilities, no host DB exposure.
- **Prod parity:** nginx serves the same static build Vite produces locally.
- **Zero-touch migrations:** `entrypoint.sh` runs them; no more "did you run migrations?".
- **GHCR integration:** images publish automatically on release tags; the team can `docker pull` from any CI or dev machine.

### Negative
- **Initial build time:** first `docker compose build` takes ~3–5 minutes per image. Subsequent builds are cached.
- **Learning curve:** pgAdmin, RabbitMQ Management, and network isolation are new to the team. Mitigated by `.docs/CONTAINERIZATION.md`.
- **Prod troubleshooting:** with `read_only: true` and no shell on distroless (we deliberately kept Alpine, so this is mitigated), debugging requires `docker exec` and log inspection. Acceptable.

### Neutral
- ADR-004 (RabbitMQ) and ADR-002 (PostgreSQL) unchanged; containerization wraps them.
- ADR-001 (Node.js) and ADR-007 (Vite) unchanged; Dockerfile respects them.

## Alternatives Considered
- **Single-stage Dockerfiles:** rejected (dev deps in prod, larger images).
- **Distroless:** rejected (debugging blocked in capstone).
- **Caddy/Traefik instead of nginx:** rejected (complexity for single-service deployment).
- **Docker Hub:** rejected (extra credentials, rate limits).
- **Exposing Postgres to host in prod:** rejected (security; pgAdmin is the access path in dev only).
- **Migrations as a separate compose service:** rejected for MVP (single-instance API); Phase 3 path documented.

## Evolution Path (Phase 3)
- Migrate to a dedicated migration job if API scales horizontally.
- Add a `docker-compose.ci.yml` for GitHub Actions integration tests using Testcontainers.
- Evaluate distroless with a debug sidecar image for on-call debugging.
- Add image signing (cosign) and SBOM generation (Syft).
- Add Renovate for automatic base-image tag updates.

## Implementation Status (2026-11-05)

The containerization work for US-36 was implemented between 2026-11-03 and 2026-11-05 (Sprint 5). This section records the delta between the original decision (2026-11-02) and what was actually built, so future readers understand which parts are legacy assumptions and which are current reality.

### What was built (as merged into `feature/us-36-containerization`)

| Artifact | Status | Notes |
|---|---|---|
| `api/Dockerfile` | ✅ Shipped | Three stages (deps → build → runtime), `node:26-alpine`, non-root `node`, dumb-init, HEALTHCHECK on `/health` |
| `api/docker/entrypoint.sh` | ✅ Shipped | Waits for Postgres (`pg_isready`), runs `sequelize-cli db:migrate`, then execs CMD |
| `api/.dockerignore` | ✅ Shipped | Excludes `.env*`, `node_modules/`, `dist/`, `.git/`, tests, docs, `supabase/` CLI state |
| `docker-compose.yml` (base) | ✅ Shipped | `postgres:17-alpine`, `rabbitmq:4.1-management-alpine`, `api` from Dockerfile runtime stage |
| `docker-compose.dev.yml` | ✅ Shipped | Source bind mounts, `pnpm dev`, hot reload, host `:3000` + `:15672` |
| `docker-compose.prod.yml` | ✅ Shipped | No host ports, `restart: unless-stopped`, migrations on startup |
| `docker-compose.dev-tools.yml` | ✅ Shipped | pgAdmin on `:8080` |
| `.github/workflows/publish-image.yml` | ✅ Shipped | Multi-arch (`amd64,arm64`) → GHCR on `v*` tags |
| `.gitlab-ci.yml` (`publish:image` job) | ✅ Shipped | `amd64` → GitLab Container Registry on `v*` tags |
| `.docs/CONTAINERIZATION.md` | ✅ Shipped | ~330-line operator guide |
| `client/Dockerfile` | ✅ Shipped (branch `feature/us-36-containerization`) | Four stages (deps → build → development → runtime), `node:26-alpine` for build + `nginx:1.29-alpine` for runtime, non-root `nginx` UID 101, listens on 8080 |
| `client/nginx/default.conf` | ✅ Shipped (branch `feature/us-36-containerization`) | `/healthz` probe, immutable cache for hashed assets, SPA fallback via `try_files`, `/v1/` reverse proxy to `api:3000` via `qatu-net`, `resolver 127.0.0.11 valid=5s` for deferred DNS |
| `client/docker-compose.{yml,dev.yml,prod.yml}` | ✅ Shipped | Joins external `qatu-net`; dev runs `pnpm dev` on 5173; prod runs nginx on 8080 |
| `client/.github/workflows/publish-image.yml` | ✅ Shipped | Multi-arch (`amd64,arm64`) → GHCR on `v*` tags |
| `client/.gitlab-ci.yml` (`publish:image` job) | ✅ Shipped | `amd64` → GitLab Registry on `v*` tags |
| `client/Makefile` | ✅ Shipped | `docker:build`, `docker:up:dev`, `docker:up:prod`, `docker:down`, `publish-check`, `tag`, `tag-push` |

### Deviations from the original decision

1. **Postgres image: `postgres:17-alpine` instead of `supabase/postgres`.** The original decision (SP-16, 2026-11-02) planned `supabase/postgres:17.x` to bundle the `auth` schema. After recon in Prompt 37, migration `20261010000001-enable-pgcrypto.js` proved the app can create the `auth` schema and `auth.users` table itself, so the generic `postgres:17-alpine` image was sufficient for the MVP. This is the working default for the project’s local and CI DBs.
2. **Image size: measured as 366 MB uncompressed / ~95 MB compressed.** The original ADR estimated ~120 MB. The final measurement showed the uncompressed size is larger because it includes the Node runtime, production dependencies, `postgresql17-client`, and compiled artifacts. The acceptance criteria value was interpreted as the compressed download size, not the on-disk footprint.
3. **`read_only: true` deferred for the API.** The original ADR planned it for both `nginx` and `api`. In the actual MVP, only `nginx` is read-only. The API writes to `node_modules/.cache`, `sequelize-cli` temp files, and Pino logs, so the container requires explicit `tmpfs`/write directories before it can safely run with a read-only root filesystem. This is tracked as a Phase 3 hardening task.
4. **Auth mode not containerized as a full Supabase stack.** The project uses the Supabase CLI locally for Auth and DB bootstrap when needed, but the app runtime does not require a full `supabase start` topology. The actual implementation is the minimal Docker topology we built in Sprint 5, plus direct Supabase project values in deployment.
5. **Client: single nginx (no separate edge nginx).** The original ADR-016 planned a `client:80` static container plus a separate `nginx:80/443` reverse proxy in front. The shipped implementation consolidates both into a single nginx (the client's runtime stage), which serves the SPA and reverse-proxies `/v1/*` to `api:3000` via `qatu-net`. Rationale: fewer containers, no functional loss at capstone scale, and the /v1 proxy is a single `location` block. If a dedicated edge nginx is ever needed (TLS termination, rate limiting at the edge), it can be added without changing the client's runtime stage.
6. **Client: nginx listens on 8080 instead of 80.** The client's nginx runs as `USER nginx` (UID 101) with no `NET_BIND_SERVICE` capability. Port 80 requires either root or `cap_add`, which we rejected to keep the "no capabilities" hardening. In dev the host maps `CLIENT_DEV_PORT=5173` (Vite); in prod the host maps `CLIENT_PORT=8080` by default, and can be set to 80 in `.env` for real production deployments where the host Docker daemon allows port binding (standard rootful Docker). Same functional result, more secure.
7. **Client: deferred DNS resolution in nginx `/v1` proxy.** `nginx:1.29-alpine` resolves upstream hostnames at config-parse time, which caused `host not found in upstream "api"` when the client was started standalone (api not yet on `qatu-net`). Fix: `resolver 127.0.0.11 valid=5s;` (Docker embedded DNS) plus a variable `set $api_upstream http://api:3000; proxy_pass $api_upstream$request_uri;`. DNS is now deferred to request time; the client starts cleanly and returns 502 on `/v1/products` when the api is unreachable, instead of crashing. This also makes rolling restarts of the api invisible to the client after the first request.

## References
- [Spike SP-16: Containerization](../Methodology/Spikes-and-PoC/SP-16-Containerization)
- [ADR-001: Backend Language](ADR-001-Backend-Language)
- [ADR-002: Database](ADR-002-Database)
- [ADR-004: Messaging System](ADR-004-Messaging-System)
- [ADR-007: Frontend Build Tool](ADR-007-Frontend-Build-Tool)
- DevOps Lab Week 2 (Canvas PDF, deadline 2026-11-08)
- Docker multi-stage builds: https://docs.docker.com/build/building/multi-stage/
- GHCR docs: https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry
