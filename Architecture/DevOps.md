---
title: DevOps
---
# DevOps

## Purpose

This page is the operational source of truth for Qatu Marketplace DevOps. It describes the dual-CI pipeline, immutable release promotion, Development and Production topologies, Ansible orchestration, secrets, quality gates, runtime configuration, verification, rollback, and the remaining Blue/Green automation gap.

Related decisions:

- [ADR-025: Cloud Deployment with Ansible](ADR/ADR-025-Cloud-Deployment-With-Ansible)
- [ADR-026: Environment Variable Management](ADR/ADR-026-Environment-Variable-Management)
- [ADR-027: Deployment Architecture](ADR/ADR-027-Deployment-Architecture)
- [ADR-028: Quality Gates and Release Versioning](ADR/ADR-028-Quality-Gates-And-Release-Versioning)
- [ADR-029: Ansible Deployment Strategy](ADR/ADR-029-Ansible-Deployment-Strategy)
- [ADR-032: Dual-CI Architecture](ADR/ADR-032-Dual-CI-Architecture)
- [ADR-033: CD Pipeline and LTS Tagging](ADR/ADR-033-CD-Pipeline-And-LTS-Tagging)
- [ADR-034: Production Deployment](ADR/ADR-034-Production-Deployment)
- [ADR-035: Frontend Runtime Configuration](ADR/ADR-035-Frontend-Runtime-Configuration)
- [ADR-036: Lab 7 Blue/Green Deployment](ADR/ADR-036-Lab-7-Blue-Green-Deployment)

## Current Release State

- Pinned Production release: `LTS-3.1.0` for `qatu-api` and `qatu-client`.
- Registry: public GHCR is the production pull source. The GitLab Container Registry remains a synchronized private copy.
- Production inventory: separate from Development; SonarQube is disabled.
- Production seeding: only allowlisted roles and categories; no sample users or products.
- Development acceptance: six API endpoints; a successful exact-digest DEV release may be promoted to LTS.
- Blue/Green: implemented as an ADR requirement and issue backlog; it is not yet represented as complete in the deployed topology.

## End-to-End CI/CD

```mermaid
flowchart LR
    Git["Gitflow<br/>feature -> develop -> main"] --> PR["Pull or merge request"]
    PR --> GH["GitHub Actions"]
    PR --> GL["GitLab CI"]

    GH --> Check["Lint, tests, build, Sonar"]
    GL --> Check
    Check --> Release["Release tag vX.Y.Z"]
    Release --> DEV["Publish DEV-X.Y.Z"]
    DEV --> DeployDev["Ansible Dev deployment"]
    DeployDev --> Accept["Six acceptance checks"]
    Accept -->|Pass| Digest["Resolve exact image digest"]
    Digest --> LTS["Tag LTS-X.Y.Z in GHCR and GitLab Registry"]
    LTS --> Approve["Protected production approval"]
    Approve --> Prod["Ansible Production deployment"]
    Prod --> Smoke["External smoke and health checks"]
    Smoke -->|Pass| Green["Promote active Green slot"]
    Smoke -->|Fail| Rollback["Restore previous LTS"]
```

Both CI platforms validate the same source SHA. Mechanical retagging may use only one provider for a documented provider-outage exception when both providers already passed validation for that SHA. The exception never bypasses acceptance testing or permits a failed source SHA.

### CI Responsibilities

| Stage | GitHub Actions | GitLab CI | Evidence |
|---|---|---|---|
| Lint and unit tests | Required | Required | Job logs and coverage |
| Integration and build | Required | Required | Test reports and immutable artifact |
| Quality gate | Qatu Way | Qatu Way | Sonar result for source SHA |
| Release image | `DEV-X.Y.Z`, `vX.Y.Z`, `latest` | Same tags and digest | GHCR and GitLab Registry |
| Acceptance | `scripts/acceptance-test.sh` | Same script | Six endpoint results |
| LTS promotion | Exact digest retag | Exact digest retag | `LTS-X.Y.Z` digest |
| Production | Protected/manual parity | Protected/manual parity | Ansible output and smoke logs |

## Deployment Topologies

### Development

- Frontend: `dev.<PUBLIC_HOSTNAME>` on host port 80.
- API: `devapi.<PUBLIC_HOSTNAME>` on host port 5000.
- SonarQube: `sonar.<PUBLIC_HOSTNAME>` on host port 9000.
- RabbitMQ: internal; management access through an SSH tunnel.
- Supabase: dedicated Development Cloud project.
- Registry: DEV or `latest` image only for normal development deployment.

### Production

- Frontend: `<PUBLIC_HOSTNAME>` on host port 80.
- API: `api.<PUBLIC_HOSTNAME>` on host port 5000.
- SonarQube: excluded with `sonarqube_enabled: false`.
- RabbitMQ: internal `qatu-backend`; no public management port.
- Supabase: dedicated Production Cloud project.
- Registry: only `LTS-X.Y.Z` images for API and client.

## Network and L4 Gateway Topology

```mermaid
flowchart LR
    User["User browser"]
    Gateway["University L4 gateway"]

    subgraph Host["Authorized Ubuntu host"]
        LB["qatu-lb<br/>port 80"]
        Client["qatu-client:8080"]
        API["qatu-api:3000"]
        MQ["qatu-rabbitmq<br/>5672 / 15672"]
        Sonar["qatu-sonarqube:9000<br/>Dev only"]

        subgraph Edge["qatu-edge"]
            LB
            Client
        end

        subgraph Net["qatu-net"]
            Client
            API
        end

        subgraph Backend["qatu-backend"]
            API
            MQ
        end
    end

    Cloud["Supabase Cloud<br/>Auth + Database + Storage"]

    User -->|"HTTPS dev or prod frontend"| Gateway
    Gateway -->|"NAT host port 80"| LB
    LB -->|"static SPA"| Client
    Client -->|"same-origin /v1"| API
    User -->|"HTTPS devapi or api subdomain"| Gateway
    Gateway -->|"NAT host port 5000"| API
    Gateway -->|"Dev only: host port 9000"| Sonar
    API -->|"SQL"| Cloud
    API -->|"Auth verification"| Cloud
    API -->|"AMQP"| MQ
    Cloud -.->|"separate Dev or Prod project"| API
```

The university gateway terminates TLS and forwards separate subdomains and host ports. RabbitMQ has no public host port. Development SonarQube is the only SonarQube service and is never routed in Production.

## Ansible 7-Role Orchestration

The deployment playbook executes these modular roles:

1. `common` — user, directories, and baseline host state.
2. `docker` — Docker Engine and Compose prerequisites.
3. `reverse-proxy` — the `qatu-lb` container and edge network.
4. `sonarqube` — Development-only quality server.
5. `qatu-rabbitmq` — broker network and persistence.
6. `qatu-api` — API environment, image pin, migration startup, and health gate.
7. `qatu-client` — static client, runtime configuration, and health gate.

The operator starts from an inventory on an operator workstation. CI validates syntax and lint, but deploy commands are protected and use a separate Vault password per environment.

## Secrets and Runtime Configuration

Ansible Vault stores environment secrets:

- `inventories/dev/group_vars/all/vault.yml`
- `inventories/prod/group_vars/all/vault.yml`

Only public browser configuration is emitted into `/config.js`:

- `API_BASE_URL`
- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`

The client startup script rejects missing required values and writes JSON safely. Nginx serves `/config.js` with `Cache-Control: no-store`. The service-role key and SMTP credentials remain server-side.

Protected or masked CI variables provide provider credentials and the Vault password mechanism. Never place secrets in release tags, Docker labels, logs, or public configuration.

## Password Recovery Deployment

The backend-mediated recovery flow uses one environment-specific Supabase project and an exact allowlisted callback:

- Development callback origin: `https://dev.<PUBLIC_HOSTNAME>`.
- Production callback origin: `https://<PUBLIC_HOSTNAME>`.
- Supabase Redirect URLs are configured separately for each project.
- `FRONTEND_URL` controls the callback origin and API CORS allowlist.
- The recovery link is exchanged server-side; browser storage does not retain recovery credentials.
- SMTP delivery, sender identity, and rate limits are managed inside each Supabase project.
- Pre-release verification includes valid, expired, replayed, malformed, and enumeration-safe cases.

## Data, Migrations, and Seeding

The API entrypoint runs migrations during startup. Production deployment requires:

- no rebuild or DEV image;
- `RUN_SEEDS=false` or equivalent production seed guard;
- only role and category seeders on the explicit allowlist;
- no sample products or users;
- a migration backward-compatible with rollback to the previous LTS artifact;
- explicit Supabase Cloud project separation.

The first Administrator is created once through `scripts/create-admin.js` using the production service-role credential in a protected server-side process.

## Quality Gates

The shared “Qatu Way” gate applies to backend and frontend code:

- 80% overall and new-code line coverage;
- A rating for reliability, maintainability, and security;
- 100% reviewed security hotspots;
- no more than 3% duplication;
- previous version as the new-code baseline.

A release cannot promote or deploy if source quality validation fails. Sonar must not analyze Production against the Development Sonar project instance.

## Health and Smoke Verification

Acceptance checks cover:

1. `GET /health`
2. `GET /v1/products`
3. `GET /v1/categories`
4. missing product UUID returns `404`
5. empty login returns `400`
6. unauthenticated `/v1/auth/me` returns `401`

Each provider uses the same script and retry policy. Production deployment adds external checks for frontend HTML, runtime `/config.js`, API reachability, database connectivity, and broker readiness. Password recovery smoke tests are required before the final demo.

## Rollback

For image rollback:

1. Verify the prior known-good `LTS-X.Y.Z` digest.
2. Require the same digest in GHCR and the GitLab Registry.
3. Redeploy the prior LTS tags through Ansible.
4. Verify frontend, API, and database-compatible health.
5. Record the release, digest, operator, timestamp, and result.

Do not roll back by selecting a DEV, `latest`, or `vX.Y.Z` tag. Database rollback is separate and requires a tested forward or backward migration. RabbitMQ message side effects must be handled by replay or dead-letter procedures.

## Security Hardening

- API and RabbitMQ ports are not exposed on the public host except the API host port mandated by L4 routing.
- PostgreSQL is internal to `qatu-backend`.
- Containers run non-root where supported and avoid privileged capabilities.
- Compose deployments use health checks and bounded restart behavior.
- TLS termination is performed by the university L4 gateway.
- HttpOnly, Secure, SameSite cookies protect sessions; CSRF uses the established double-submit mechanism.
- Audit logs exclude passwords, cookies, authorization headers, recovery credentials, and service-role secrets.
- Admin and recovery operations require server-verified authorization.

## Disaster Recovery

| Component | Recovery source | Procedure |
|---|---|---|
| API or client | Previous LTS digest | Redeploy through Ansible; verify external health |
| Database | Supabase backup/PITR | Restore through the provider; apply migration status review |
| RabbitMQ | Persistent volume | Restart; inspect durable queues and dead letters |
| Runtime config | Vault and inventory | Re-render and restart client/API containers |
| Supabase Auth | Supabase project configuration | Restore project settings and exact Redirect URLs |
| Registry | GHCR plus GitLab Registry | Re-publish only the immutable matching digest |

Target RTO and RPO must be measured in the live environment and documented from backup evidence before the final demo. “Automated backup exists” is not itself disaster recovery.

## Lab 7 Status

| Item | Status |
|---|---|
| Dual-CI validation | Partially complete; parity must be proven on the final source SHA |
| Development Recreate deployment | Partially complete; must be automated in the delivery pipeline |
| Six API acceptance checks | Implemented script, pending environment evidence |
| DEV-to-LTS digest promotion | Implemented under ADR-033, pending end-to-end release evidence |
| Production LTS Ansible deployment | Implemented as a pinned release path |
| Production Blue/Green for API and client | Missing; ADR-036 and SP-34 define the implementation backlog |
| External smoke and rollback evidence | Missing or partially manual |
| Password recovery environment alignment | Accepted design; runtime, SMTP, allowlist, and callback evidence missing |

## References

- [Deployment and Environments](Deployment-and-Environments)
- [ADR Index](ADR)
- [SP-33: Acceptance Testing Strategy](../Methodology/Spikes-and-PoC/SP-33-Acceptance-Testing-Strategy)
- [SP-34: Blue/Green Deployment Automation](../Methodology/Spikes-and-PoC/SP-34-Blue-Green-Deployment-Automation)
- [SP-35: Password Recovery Deployment](../Methodology/Spikes-and-PoC/SP-35-Password-Recovery-Deployment)
