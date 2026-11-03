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
| `api` | `node:22-alpine` | `3000:3000` | `expose: 3000` | `node` (1001) |
| `client` | `nginx:1.27-alpine` | `5173:5173` (Vite) | `expose: 80` | `nginx` (101) |
| `nginx` | `nginx:1.27-alpine` | not used | `80:80`, `443:443` | `nginx` (101) |
| `postgres` | `postgres:16-alpine` | `expose: 5432` | `expose: 5432` | `postgres` |
| `rabbitmq` | `rabbitmq:3.13-management-alpine` | `expose: 5672`, `5672:5672`, `15672:15672` | `expose: 5672` | `rabbitmq` |
| `pgadmin` | `dpage/pgadmin4:8` | `8080:80` | not deployed | `pgadmin` |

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
| `read_only: true` | nginx, api | Root FS is read-only; write paths are tmpfs mounts (`/tmp`, `/app/logs`). |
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
            ghcr.io/jala-university1/qatu-${{ github.event.repository.name }}:${{ github.ref_name }}
            ghcr.io/jala-university1/qatu-${{ github.event.repository.name }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

**Image names:**
- `ghcr.io/jala-university1/qatu-api` (backend).
- `ghcr.io/jala-university1/qatu-client` (frontend).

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
- **Small images:** backend ~120 MB vs ~1 GB for a single-stage build; frontend ~25 MB.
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

## References
- [Spike SP-16: Containerization](../Methodology/Spikes-and-PoC/SP-16-Containerization)
- [ADR-001: Backend Language](ADR-001-Backend-Language)
- [ADR-002: Database](ADR-002-Database)
- [ADR-004: Messaging System](ADR-004-Messaging-System)
- [ADR-007: Frontend Build Tool](ADR-007-Frontend-Build-Tool)
- DevOps Lab Week 2 (Canvas PDF, deadline 2026-11-08)
- Docker multi-stage builds: https://docs.docker.com/build/building/multi-stage/
- GHCR docs: https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry
