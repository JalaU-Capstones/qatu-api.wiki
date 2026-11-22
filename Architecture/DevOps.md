---
title: DevOps
---
# DevOps

## Purpose
This page documents the DevOps setup of Qatu Marketplace: the development and production topologies, the network isolation model, TLS termination, container best practices, and the anti-patterns the team explicitly avoids. It is the authoritative reference for how the system is built, run, and hardened across environments.

Companion artifacts:
- [SP-16: Containerization](../Methodology/Spikes-and-PoC/SP-16-Containerization) — the research spike
- [ADR-016: Containerization](ADR/ADR-016-Containerization) — the base containerization decision
- [ADR-018: DevOps Topology](ADR/ADR-018-DevOps-Topology) — the multi-network + LB + SSL decision documented on this page
- Lab source: DevOps Lab Week 3 (Contenerización II), due 2026-11-15 23:59 UTC-4

## Status
In progress — being completed as part of DevOps Lab Week 3. Tracking issues:

| # | Title | Owner | Milestone | SP |
|---|-------|-------|-----------|-----|
| [#3](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/3) | Backend Compose Hardening + back-end network | @Gadrilee | CI for Back End | 2 |
| [#4](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/4) | Frontend LB (nginx) + front-end network | @agusmounier | CI for Front End | 2 |
| [#5](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/5) | Self-signed SSL cert + nginx TLS termination | @Leotopo | CI for Front End | 2 |
| [#6](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/6) | Wiki DevOps page + ADR-018 + full integration test | @CodeWithBotinaOficial | CI for Front End | 3 |

## Overview

Qatu Marketplace runs across three logically isolated zones:

1. **Public zone** — what the browser can reach. In dev, only the Vite dev server (5173). In prod, only the `lb` nginx (443 TLS), which terminates TLS and forwards plain HTTP to the SPA.
2. **Application zone** — the SPA (`client` nginx on 8080) and the API (`api` Node.js on 3000). They communicate over the cross-repo `qatu-net` bridge, kept separate from the public zone so neither can reach the database directly.
3. **Data zone** — PostgreSQL and RabbitMQ, joined to `back-end` only, never exposed to the host in production.

The `lb` service exists to separate **public exposure** from **application exposure**. The SPA container should never need TLS logic; the API should never see the public network. Each additional hop is a boundary where policy (TLS, headers, rate limiting, WAF) can be enforced.

## Development Topology

```mermaid
flowchart LR
    Browser["Browser<br/>http://localhost:5173"]
    Client["client<br/>Vite dev :5173"]
    Api["api<br/>Node.js :3000"]
    Pg[("postgres:17<br/>volume: postgres_data")]
    Mq[("rabbitmq:4.1<br/>volume: rabbitmq_data")]
    Supa["Supabase CLI on host<br/>:54321"]

    Browser -->|HTTP| Client
    Client -->|/v1/*| Api
    Api -->|TCP 5432| Pg
    Api -->|AMQP 5672| Mq
    Api -.->|auth verify| Supa
```

- **`client` runs Vite** in a bind-mounted container; Hot Module Replacement is the reason dev mode exists separately from the nginx SPA.
- **`api` runs nodemon** with the source bind-mounted; migrations apply on container start via `docker/entrypoint.sh`.
- **Postgres and RabbitMQ use `expose`** — never `ports`. Only pgAdmin (dev tools overlay) can reach postgres, and only through the internal network.
- **Auth** uses `host.docker.internal:54321` to reach the Supabase CLI running on the developer's host (Mode A). Production uses Supabase Cloud (Mode C).

## Production Topology

```mermaid
flowchart LR
    Browser["Browser<br/>https://localhost:8443"]
    Lb["lb nginx<br/>:443 TLS termination"]
    Client["client nginx<br/>:8080 SPA + /v1 proxy"]
    Api["api Node.js<br/>:3000"]
    Pg[("postgres:17<br/>volume: postgres_data")]
    Mq[("rabbitmq:4.1<br/>volume: rabbitmq_data")]
    Supa["Supabase Cloud<br/>(Mode C)"]

    Browser -->|HTTPS 8443| Lb
    Lb -->|HTTP| Client
    Client -->|HTTP /v1/*| Api
    Api -->|TCP 5432| Pg
    Api -->|AMQP 5672| Mq
    Api -.->|auth verify| Supa
```

Differences from dev:
- **TLS terminates at `lb`** — a self-signed certificate in dev/staging; a CA-signed certificate (Let's Encrypt or corporate CA) in production.
- **HTTP (80) is redirected** to HTTPS (443) at `lb`; no plaintext path exists.
- **`client` runs nginx**, not Vite. The SPA is a static build baked into the image; `nginx/default.conf` implements SPA fallback + `/v1/` proxy to `api:3000`.
- **No host ports** for `postgres` or `rabbitmq`. Neither is reachable from the host in prod; both use `expose` only.
- **Migrations run automatically** on `api` startup via `entrypoint.sh` (guarded by `RUN_MIGRATIONS=true`).

## Network Isolation

```mermaid
flowchart TB
    subgraph external["External / Browser"]
        Browser["Browser"]
    end

    subgraph fe["front-end network (isolated)"]
        Lb["lb nginx<br/>:80 + :443 TLS"]
        Client["client nginx<br/>:8080"]
    end

    subgraph qt["qatu-net bridge (cross-repo only)"]
        ClientBridge["client"]
        ApiBridge["api"]
    end

    subgraph be["back-end network (isolated)"]
        Api["api<br/>:3000"]
        Pg[("postgres")]
        Mq[("rabbitmq")]
    end

    Browser -->|HTTPS :8443| Lb
    Lb -->|HTTP| Client
    Client -.->|same container| ClientBridge
    ClientBridge -->|HTTP /v1| ApiBridge
    ApiBridge -.->|same container| Api
    Api --> Pg
    Api --> Mq
```

### Zones and membership

| Network | Type | Services | Purpose | Reachable from host? |
|---------|------|----------|---------|----------------------|
| `front-end` | bridge (compose-scoped) | `lb`, `client` | TLS termination + SPA serving | Only `lb:8443` (through port mapping) |
| `back-end` | bridge (compose-scoped) | `api`, `postgres`, `rabbitmq` | Data-plane traffic | No |
| `qatu-net` | bridge (external, shared) | `client`, `api` | Cross-repo communication (`/v1` proxy) | No |

**Why three networks instead of one?** — A single flat network allows any compromised container to reach any other. Isolating `postgres` and `rabbitmq` behind `back-end` means a compromised `lb` (the most exposed service) cannot even open a TCP socket to the database. `qatu-net` exists only because the SPA (`client`) and the API (`api`) live in **separate Git repositories** and therefore separate Compose projects; it bridges them without granting database access.

## SSL / TLS Flow

1. **Certificate generation (dev/staging only)** — `client/scripts/generate-dev-certs.sh` creates a self-signed cert using the host's local LAN IP as CN and SAN (`openssl req -x509 -newkey rsa:2048 -nodes -days 365`). The cert never leaves the machine; `client/nginx/certs/` is git-ignored.
2. **Browser** connects to `https://<local-ip>:8443`. Because the cert is self-signed, the browser warns once — expected for a dev environment. In production, the certificate is signed by a trusted CA and no warning occurs.
3. **`lb` nginx** terminates TLS, redirects HTTP→HTTPS, adds HSTS, and forwards plain HTTP to `client:8080`.
4. **`client` nginx** serves the SPA and proxies `/v1/*` to `api:3000` over `qatu-net`.
5. **`api`** never sees TLS; it only sees plain HTTP from within the trusted `qatu-net` bridge.

**TLS policy enforced at `lb`:**
- `ssl_protocols TLSv1.2 TLSv1.3` — TLS 1.0/1.1 rejected at handshake.
- `ssl_ciphers HIGH:!aNULL:!MD5` — no anonymous ciphers, no MD5, no export ciphers.
- `Strict-Transport-Security: max-age=31536000` — one-year HSTS, forcing HTTPS on subsequent visits.
- **HTTP (80) → HTTPS (443)** redirect with `return 301 https://$host$request_uri;`.

## Best Practices Checklist

| Control | Where enforced | Why |
|---------|----------------|-----|
| Non-root user in containers | `Dockerfile` (`USER node` for api, `USER 101` for nginx) | Blast-radius reduction if RCE; cannot bind <1024, cannot write to system paths. |
| `cap_drop: ALL` + specific `cap_add` | `docker-compose.yml` | Explicit allow-list of Linux capabilities; no ambient privilege. |
| `security_opt: no-new-privileges` | `docker-compose.yml` | Prevents setuid/setgid escalation inside the container. |
| Healthchecks on every service | `docker-compose.yml` + overrides | Compose waits for real readiness; orchestrator can restart unhealthy containers. |
| Named volumes for persistence | `docker-compose.yml` | Data survives `docker compose down`; volumes are portable across hosts. |
| Secrets via `.env`, never baked in | `Dockerfile` + `.dockerignore` + `.gitignore` | `.env` is git-ignored; `.env.example` is the shared template; nothing sensitive in the image. |
| Config over hardcoded values | `${VAR:-default}` in Compose | Same image runs in dev/staging/prod by env override; no rebuilds per environment. |
| `expose` instead of `ports` for DB and broker | `docker-compose.prod.yml` | Neither is reachable from the host; only container-to-container inside `back-end`. |
| Pinned image tags (never `:latest` in prod) | `docker-compose.yml` | Reproducible builds; no surprise upgrades. `postgres:17-alpine`, `rabbitmq:4.1-management-alpine`, `nginx:1.29-alpine`. |
| `.dockerignore` exclusions | Both repos | Build context does not include `node_modules`, `.git`, `.env`, `certs/`. |
| Multi-stage Dockerfile | Both repos | Build tools and dev dependencies never reach the runtime stage; final image is minimal. |
| TLS 1.2+ only | `lb` nginx | SSL Labs and OWASP ASVS compliant; TLS 1.0/1.1 are deprecated and unsafe. |
| HTTP→HTTPS redirect | `lb` nginx | Prevents plaintext leakage on first visit and on typos. |
| HSTS | `lb` nginx | Forces HTTPS for the max-age window; protects against downgrade. |

## What We Want to Achieve

- **Reproducible dev environment** — a teammate clones both repos, copies `.env.example` to `.env`, runs one compose command, and has a working stack in under five minutes.
- **Prod parity** — the runtime image is the same in staging and production; only env vars differ.
- **Defense in depth** — every network boundary is a real boundary; compromising one tier does not grant access to the next.
- **Least privilege** — non-root, no capabilities beyond what the workload needs, no host filesystem access.
- **Observable failures** — every service has a healthcheck; a failing migration or unreachable DB surfaces immediately instead of failing silently.
- **Automated operational tasks** — migrations run on API startup; secrets load from `.env`; certificates generate from a single script.
- **Documented decisions** — every non-obvious architectural choice is in an ADR; every container tweak is in `.docs/CONTAINERIZATION.md`.

## What We Want to Avoid

| Anti-pattern | Risk | How we prevent it |
|--------------|------|-------------------|
| Running containers as root | RCE escalates to full container control; CVEs are worse. | `USER node` / `USER 101` in Dockerfiles. |
| Publishing `postgres:5432` or `rabbitmq:5672` to the host | Database and broker exposed to the LAN; brute force, data leak. | `expose` only; `ports` in prod override **omitted**. |
| Storing secrets in `Dockerfile`, `compose.yml`, or the image | Secrets leak into registries and image history. | `.env` + `.env.example`; `.dockerignore` excludes `.env`. |
| Using a single flat network for everything | Any compromised service can reach the database. | 3 networks: `front-end`, `back-end`, `qatu-net`. |
| Shipping `node_modules` / dev dependencies in the runtime image | Image size bloat; CVE surface includes build tools. | Multi-stage build; `pnpm install --prod` in runtime stage. |
| Using `:latest` for base images in prod | Silent breaking changes on rebuild. | Pinned tags (`postgres:17-alpine`, `nginx:1.29-alpine`, etc.). |
| Building a different image per environment | "Works on my machine" becomes "works in staging only". | One image; env vars override at runtime. |
| Manual migrations or manual seed | Drift between environments. | `entrypoint.sh` runs `sequelize-cli db:migrate` before starting the app. |
| Copying `.env` across environments | Prod secrets leak to dev machines. | Each environment has its own `.env`, generated from `.env.example`. |
| Committing TLS certificates | Cert leak; cannot rotate cleanly. | `nginx/certs/` is git-ignored; `generate-dev-certs.sh` regenerates per developer. |

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `lb` container logs `nginx: [emerg] cannot load certificate` | Certificate files missing or unreadable. | Run `client/scripts/generate-dev-certs.sh`; confirm `client/nginx/certs/{server.crt,server.key}` exist and are readable by UID 101. |
| `client` container cannot resolve `api` | `client` not attached to `qatu-net`; `qatu-net` not created. | `docker network create qatu-net` (or start `api` compose first — it creates the network). Verify with `docker network inspect qatu-net`. |
| `docker compose up` fails with `port 8443 already in use` | Another process bound 8443. | `lsof -i :8443`; stop the conflicting process or set `CLIENT_SSL_PORT=<free-port>` in `.env`. |
| `api` healthcheck fails immediately after start | Migrations still running or DB unreachable. | `docker compose logs api`; confirm `postgres` is `healthy` before `api` starts (`depends_on: condition: service_healthy`). |
| Browser shows `NET::ERR_CERT_AUTHORITY_INVALID` | Self-signed cert not yet trusted. | Expected in dev. Either click "proceed anyway" or import `server.crt` into your browser/system trust store. |
| `curl -k https://localhost:8443/v1/products` returns 502 | `client` cannot reach `api`; `api` not on `qatu-net`. | `docker compose logs client`; confirm `client` compose and `api` compose are on the same `qatu-net`. |
| `docker compose config` warns about unknown variable | Missing `.env` or missing key in `.env.example`. | `cp .env.example .env`; add any custom key to both `.env` and `.env.example`. |
| `TLS 1.1` connection succeeds unexpectedly | `lb.conf` not reloaded after edit. | `docker compose restart lb`. Confirm via `openssl s_client -connect localhost:8443 -tls1_1` fails. |

## Verification Commands

Run these to prove the setup works end-to-end:

```bash
# 1. All services healthy
docker compose -f docker-compose.yml -f docker-compose.prod.yml ps

# 2. Network isolation
docker network inspect back-end | jq '.[0].Containers | keys'
docker network inspect front-end | jq '.[0].Containers | keys'
docker network inspect qatu-net  | jq '.[0].Containers | keys'

# 3. TLS handshake succeeds on modern protocols
openssl s_client -connect localhost:8443 -tls1_2 < /dev/null
openssl s_client -connect localhost:8443 -tls1_3 < /dev/null

# 4. TLS 1.0/1.1 is rejected
openssl s_client -connect localhost:8443 -tls1_1 < /dev/null || echo "TLS 1.1 correctly rejected"

# 5. HTTP redirects to HTTPS
curl -sI http://localhost:8080 | grep -E '^(HTTP|Location)'

# 6. Certificate SAN covers localhost + LAN IP
openssl x509 -in client/nginx/certs/server.crt -noout -subject -ext subjectAltName

# 7. End-to-end chain: lb → client → api
curl -k https://localhost:8443/            | head -5   # SPA HTML
curl -k https://localhost:8443/v1/products | head -20  # products JSON

# 8. Data persistence
docker compose -f docker-compose.yml -f docker-compose.prod.yml down
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
docker volume ls | grep -E 'postgres_data|rabbitmq_data'
```

## Conclusions

- **Isolated networks are cheap and effective.** Three networks cost nothing in operational overhead but eliminate an entire class of lateral-movement attacks. `postgres` is now unreachable except from `api`.
- **Multi-stage builds keep the attack surface honest.** The `api` runtime image contains no TypeScript, no dev dependencies, and no shell-heavy base — because the build stage is discarded.
- **The `lb` is a policy point, not just a proxy.** TLS termination, HTTP→HTTPS redirect, HSTS, and future rate limiting all happen at one boundary instead of being scattered across application code.
- **Reproducibility comes from ignoring defaults.** Pinned base images, `.env` externalization, and a single entrypoint that runs migrations mean two developers get the same stack on Day 1.
- **What we explicitly avoided matters as much as what we built.** Publishing the database to the host, running as root, and committing certificates are the three shortcuts that most often destroy a small team's ability to move fast safely. None of them are possible in this setup.
- **The residual gap is production hardening** — replacing the self-signed cert with a CA-signed one, offloading secrets to a secret manager, and enabling read-only root filesystems where feasible. These are documented in [ADR-018](ADR/ADR-018-DevOps-Topology) under "Future work" and tracked as Sprint 7+ candidates.

## References
- [SP-16: Containerization](../Methodology/Spikes-and-PoC/SP-16-Containerization)
- [ADR-016: Containerization](ADR/ADR-016-Containerization)
- [ADR-018: DevOps Topology](ADR/ADR-018-DevOps-Topology)
- [Deployment and Environments](Deployment-and-Environments)
- [Security](Security)
- DevOps Lab Week 3 source: `Laboratorio_Semana_3-Contenerización_II.pdf`
- Tracking issues: [#3](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/3) · [#4](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/4) · [#5](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/5) · [#6](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/6)

## Semantic Versioning & Release Process

Qatu uses **Semantic Versioning 2.0.0 (SemVer)** for its releases.

### Version number format

`MAJOR.MINOR.PATCH` (e.g., `2.0.0`).

| Component | Increment when |
|-----------|---------------|
| MAJOR | Breaking changes: API contract, DB schema, deployment topology, session/auth model |
| MINOR | New features, backward compatible |
| PATCH | Bug fixes, backward compatible |

### Version history

| Tag | Highlights |
|-----|-----------|
| `v1.0.0` | First public-facing release — auth, catalog, cart, checkout, seller applications, seller product CRUD, admin surface. |
| `v2.0.0` | **MAJOR** bump. Breaking infrastructure changes (see below). |

### v2.0.0 — Why MAJOR (not MINOR/PATCH)

The team introduced infrastructure-breaking changes since `v1.0.0`:

1. **ADR-012 — HttpOnly cookies:** Session storage moved from Bearer
   tokens (client-accessible) to HttpOnly cookies (server-managed).
   Any client relying on localStorage tokens must upgrade.
2. **ADR-018 — Three-network isolation:** Docker Compose topology
   split into `front-end`, `back-end`, and `qatu-net`. Affects
   deployment configuration and inter-service discovery.
3. **ADR-019 — Image URL strategy:** API responses now resolve image
   paths to full URLs at read time (`resolveImageUrl()` inside DTOs).
   Previously raw paths were returned. Clients that resolved paths
   themselves must adapt to receiving full URLs.
4. **ADR-020 — Database topology:** Single Postgres, two schema
   owners (Supabase owns `auth`/`storage`; Sequelize owns `public`).
   Affects migrations, bootstrap sequence, and CI test setup.

Per SemVer, breaking changes increment MAJOR → `2.0.0`.

### Release workflow

```bash
# 1. From develop, create the release branch
git checkout develop && git pull origin develop
git checkout -b release/vX.Y.Z

# 2. Bump package.json version (0.x.y → X.Y.Z)
#    Both api and client repos must use the SAME version.

# 3. Commit and push the release branch
git add package.json
git commit -m "chore(release): bump version to X.Y.Z"
git push origin release/vX.Y.Z
git push github release/vX.Y.Z   # api only; client has its own remotes

# 4. Wait for branch CI green on both remotes

# 5. Create and push the tag
git tag vX.Y.Z -m "Release vX.Y.Z"
git push origin vX.Y.Z
git push github vX.Y.Z
# → CI pipeline push-image job publishes:
#    • DEV-X.Y.Z (Lab 4 naming) to GitLab Container Registry
#    • vX.Y.Z + latest to GitLab Container Registry
#    • vX.Y.Z + latest to GHCR (via GitHub Actions publish-image.yml)

# 6. Wait for tag pipelines green on both remotes

# 7. Create release notes on both remotes
glab release create vX.Y.Z --notes-file release-notes.md
gh release create vX.Y.Z --notes-file release-notes.md

# 8. Open MR/PR release/vX.Y.Z → main (both remotes)
#    Requires ≥1 approval before merge.

# 9. Sync main back to develop (GitLab only)
git checkout main && git pull origin main
git checkout -b sync/main-to-develop main
# (open MR main → develop, merge)

# 10. Decide next-cycle version on develop
#     Either leave at X.Y.Z until next release branch, or bump to
#     X.(Y+1).0-SNAPSHOT. Team convention: leave at X.Y.Z until the
#     next release/vX.Y.Z branch is created.
```

### Container image tags per release

Every release publishes 3 tags per registry:

| Tag | Format | Mutability | Registry |
|-----|--------|-----------|----------|
| `DEV-X.Y.Z` | `DEV-2.0.0` | Immutable | GitLab Container Registry |
| `vX.Y.Z` | `v2.0.0` | Immutable | Both registries |
| `latest` | `latest` | Mutable | Both registries |

The `DEV-` prefix satisfies the DevOps Lab Week 4 naming convention.
The `vX.Y.Z` tag is the SemVer-canonical name and is also published
for backward compatibility with clients that expect it. `latest`
always points to the newest release.

The version is computed **at pipeline runtime** from
`$CI_COMMIT_TAG` (primary source) and cross-checked against
`package.json` (drift guard). If the tag and package.json disagree,
the pipeline fails — this prevents accidental version drift between
git tags and the manifest.

### Rollback

If a release is broken:

```bash
# 1. Delete tag locally
git tag -d vX.Y.Z

# 2. Delete tag on both remotes
git push origin :refs/tags/vX.Y.Z
git push github :refs/tags/vX.Y.Z

# 3. Fix the issue on a new commit (do NOT amend the existing one)
# 4. Push fix, wait for branch CI green
# 5. Re-create the tag and re-push
#    (annotated tag will point to the fix commit)

# Do NOT force-push tags — always delete + re-create.
```

For containers: delete the `latest` and `DEV-X.Y.Z` tags from both
registries via the web UI, then re-publish from the corrected commit
(which happens automatically on tag re-push).

### References

- [ADR-012: Auth Session (HttpOnly Cookies)](ADR/ADR-012-Auth-Session-HttpOnly)
- [ADR-018: DevOps Topology](ADR/ADR-018-DevOps-Topology)
- [ADR-019: Image Delivery URL Strategy](ADR/ADR-019-Image-Delivery-URL-Strategy)
- [ADR-020: Database Topology and Schema Ownership](ADR/ADR-020-Database-Topology-and-Schema-Ownership)
- CI pipeline details: see `.docs/CI.md` in the `api` repo

