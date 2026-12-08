---
title: Deployment-and-Environments
---
# Deployment and Environments

## Environment Model

| Environment | Purpose | Public routing | Database/Auth | RabbitMQ | SonarQube |
|---|---|---|---|---|---|
| Local | Developer implementation | localhost ports | Supabase CLI or Dev project | Docker broker | Optional local |
| Development | Pre-production integration | `dev.<PUBLIC_HOSTNAME>` / `devapi.<PUBLIC_HOSTNAME>` | Separate Dev Supabase project | Internal container | Enabled on host port 9000 |
| Production | Live marketplace | `<PUBLIC_HOSTNAME>` / `api.<PUBLIC_HOSTNAME>` | Separate Prod Supabase project | Internal container | Disabled |

No live target IP or institutional hostname is stored in Wiki or source examples.

## L4 Routing

The university gateway performs TLS and NAT forwarding:

| Environment | Service | External subdomain | VM host port | Container |
|---|---|---|---|---|
| Dev | Frontend | `dev.<PUBLIC_HOSTNAME>` | 80 | `qatu-client:8080` |
| Dev | API | `devapi.<PUBLIC_HOSTNAME>` | 5000 | `qatu-api:3000` |
| Dev | SonarQube | `sonar.<PUBLIC_HOSTNAME>` | 9000 | `qatu-sonarqube:9000` |
| Prod | Frontend | `<PUBLIC_HOSTNAME>` | 80 | `qatu-client:8080` |
| Prod | API | `api.<PUBLIC_HOSTNAME>` | 5000 | `qatu-api:3000` |

RabbitMQ publishes no public port. Its management UI is accessed through an SSH tunnel.

## CI/CD Stages

### Pull and merge requests

- lint, test, build, and Sonar checks;
- frontend and API Docker build validation;
- Ansible YAML and playbook syntax validation.

### Development publication

- release tag produces `DEV-X.Y.Z`, `vX.Y.Z`, and `latest`;
- Ansible deploys the approved Development artifact;
- six API acceptance checks run before LTS promotion;
- recovery smoke tests are added for the Password Recovery live flow.

### LTS promotion

Only exact-tested image digests move to `LTS-X.Y.Z`. GHCR and GitLab Container Registry copies must resolve to the same manifest digest.

### Production publication

- protected/manual approval;
- pull exact `LTS-X.Y.Z` API and client images;
- execute Ansible against `inventories/prod/hosts.yml`;
- run external frontend/API smoke checks;
- switch traffic to Green after [ADR-036](ADR/ADR-036-Lab-7-Blue-Green-Deployment) is implemented;
- roll back to the previous LTS on failure.

## Image and Registry Contract

| Tag | Purpose |
|---|---|
| `vX.Y.Z` | Human-readable release |
| `DEV-X.Y.Z` | Development-tested artifact |
| `latest` | Development convenience only |
| `LTS-X.Y.Z` | Immutable production-ready artifact |

Production never uses `DEV-X.Y.Z`, `latest`, or a rebuild. Tag names are not deployment proof; the manifest digest is the immutable identity.

## Secrets and Configuration

| Surface | Local | CI | Server |
|---|---|---|---|
| App secrets | `.env`, git-ignored | masked/protected variables | Ansible Vault |
| Vault password | operator file | separate protected CI variable | not stored in the inventory |
| Supabase public values | `.env.example` plus local project | environment variables | prod/dev Vault and `/config.js` |
| Supabase service role | local secret only | protected server side | Vault only |
| Registry writes | Docker login | least-privilege token per platform | not required for public pulls |
| CA or gateway | university managed | no local certificate needed | host access and Vault where applicable |

The frontend reads `window.APP_CONFIG` first, with local `import.meta.env` fallback. Production `/config.js` is regenerated at startup and has `Cache-Control: no-store`.

## Database and Supabase

- Separate Supabase projects for Dev and Production.
- Supabase owns `auth.*` and `storage.*`.
- Sequelize owns application tables in `public.*`.
- API startup runs migrations.
- Production `RUN_SEEDS=false` and a seeder allowlist prevent sample data.
- Verified role and category seeders may be run explicitly.
- Admin bootstrap uses `scripts/create-admin.js` once with the service-role credential.

Password recovery callbacks use separate Supabase Redirect URL allowlists and exact environment `FRONTEND_URL` values.

## Rollback Runbook

1. Record the failed release tag and manifest digest.
2. Confirm the previous `LTS-X.Y.Z` is health-compatible with the database.
3. Redeploy the previous API and frontend tags through Ansible.
4. Verify `GET /health`, frontend HTML, `/config.js`, and external API routes.
5. Re-run database-compatible smoke checks.
6. Restore external traffic to the prior slot when ADR-036 is active.
7. Record the operator, timestamp, digest, and evidence.

Do not automatically run migration undo. Database reversibility must be designed and tested before release. If a migration is not backward-compatible, block LTS promotion or stop deployment.

## Disaster Recovery

| Component | Backup or source | Recovery action |
|---|---|---|
| API/client | GHCR and GitLab Registry | Redeploy previous immutable digest |
| PostgreSQL/Auth/Storage | Supabase backup/PITR | Restore provider resources and validate RLS |
| RabbitMQ | Docker named volume | Restart and inspect durable queues/dead letters |
| Secrets | Ansible Vault backup | Re-render environment files and rotate exposed credentials |
| Runtime frontend config | inventory and Vault | Recreate `/config.js` and restart client |
| Supabase redirect/SMTP | project configuration export | Restore exact allowlists and sender settings |

The team must test restore procedures and document measured RTO/RPO for the live demo.

## Verification Checklist

- Dev and Prod inventories parse successfully.
- Sonar is enabled in Dev and disabled in Production.
- LTS pins resolve to images that exist and have matching registry digests.
- API health and six acceptance endpoints pass.
- Frontend health and runtime config pass.
- Database migrations finish before traffic is accepted.
- No sample seed runs in Production.
- Recovery callback, replay, expiry, and CSRF behaviors pass.
- Rollback to the previous LTS restores user traffic.
- No secret, target IP, or live credential appears in logs or Wiki.

## References

- [DevOps](DevOps)
- [ADR-027: Deployment Architecture](ADR/ADR-027-Deployment-Architecture)
- [ADR-029: Ansible Deployment Strategy](ADR/ADR-029-Ansible-Deployment-Strategy)
- [ADR-033: CD Pipeline and LTS Tagging](ADR/ADR-033-CD-Pipeline-And-LTS-Tagging)
- [ADR-034: Production Deployment](ADR/ADR-034-Production-Deployment)
- [ADR-035: Frontend Runtime Configuration](ADR/ADR-035-Frontend-Runtime-Configuration)
- [ADR-036: Blue/Green Deployment](ADR/ADR-036-Lab-7-Blue-Green-Deployment)
