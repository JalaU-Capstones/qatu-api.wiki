---
title: SP-31-Production-Readiness-Gap-Analysis
---
# Spike SP-31: Production Readiness Gap Analysis

## Objective
Assess the existing deployment-related spikes and ADRs against the production and dual-CI requirements, identify gaps that block the Dec 6 deliverable, and recommend the documentation needed before production deployment.

## Timebox
- Date: 2026-12-02
- Scope: Documentation-only review of SP-24 through SP-28, SP-19, ADR-025 through ADR-029, and ADR-020 against the 15 requirements below.

## Participants
- Not recorded (documentation-only review).

## Context
The deployment model has moved beyond dev-only use. The Dec 6 lab deliverable requires equivalent GitHub Actions and GitLab CI pipelines, and the backend and frontend release flows must promote tested images to LTS tags. Production deployment and operation also require explicit environment, security, database, monitoring, and rollback decisions. This spike assesses what the existing documents actually specify; it does not claim that the requirements have been implemented.

## Method
Read each of the 12 requested documents in the wiki working copy, then assessed each against every numbered canonical requirement. “Yes” means the document explicitly covers the requirement; “Partial” means it covers a related part but leaves a material requirement unresolved; “No” means it does not address it. Gaps are BLOCKER for requirements 1–4 and HIGH for requirements 5–15. The grouped gap entries below name both documents separately so that each document is assessed independently.

## Production Requirements (canonical)
1. **Dual-CI parity:** Every repo (tracking, qatu-api, qatu-client) has equivalent GitHub Actions and GitLab CI workflows: same lint rules, test commands, build steps, acceptance criteria, and secret names.
2. **Acceptance-test CD for BE:** After dev deploy, check at least six API endpoints with `curl` for HTTP 200; on success retag `DEV-X.Y.Z` to `LTS-X.Y.Z`, push to `ghcr.io/jalau-capstones/<image>`, and run this in both CIs.
3. **LTS-tagging CD for FE:** Promote `DEV-X.Y.Z` to `LTS-X.Y.Z`, push to GHCR, and run in both CIs.
4. **Prod deployment of LTS tags:** Ansible deploys LTS-tagged images to `<PROD_TARGET_IP>` via SSH using an inventory separate from dev.
5. **Environment separation:** Dev and prod have separate `inventories/<env>/`, Vault files, `.env` values, Docker Compose stacks, and GHCR image tags.
6. **L4 subdomain architecture:** Each environment has distinct frontend and API subdomains, plus dev-only Sonar, routed through distinct VM host ports. The documented host ports are frontend 80, API 5000, and dev-only Sonar 9000. Use `<DEV_PUBLIC_HOSTNAME>`, `<PROD_PUBLIC_HOSTNAME>`, and `<API_SUBDOMAIN_PREFIX>` placeholders.
7. **Prod TLS:** Production uses CA-signed certificates, not self-signed certificates. Dev may continue with self-signed TLS; the distinction must be explicit.
8. **Prod secrets:** Production uses a Vault file separate from dev, and the documentation states whether the operator password is shared or separate.
9. **Prod rollback:** Playbooks roll back from an LTS tag to the previous LTS tag, not to a DEV tag.
10. **Prod monitoring:** At minimum, container `HEALTHCHECK`s, load-balancer upstream health, and an externally reachable `/health` endpoint per service.
11. **Data/schema production:** Production uses a Supabase Cloud project separate from dev; migrations run in production via `entrypoint.sh` on container start (per ADR-016); ADR-020 explicitly covers production schema ownership.
12. **Registry:** Decide whether production GHCR images are public. If private, document credentials management for both CI platforms.
13. **Secrets in CI:** Use identical secret names stored independently in GitHub Actions secrets and GitLab CI/CD variables, masked and protected on both.
14. **Rollback verification:** Document a bad-production-deploy rollback procedure executable from either CI platform.
15. **Registry/Sonar reachability:** SonarQube is dev-only; production CI must not scan against dev Sonar. Document gate behavior per environment.

## Findings by Document

### SP-24 / ADR-025 — Cloud Deployment with Ansible

#### Summary
SP-24 recommends Ansible on an authorized Ubuntu LTS VM, reusing Compose and immutable image references. It calls out production TLS, secrets, health checks, backups, and rollback as deployment gates. ADR-025 formalizes those principles, including CA-issued production TLS and dev/staging self-signed TLS, but does not define the new LTS promotion flow or a production inventory.

#### Gaps
- **Req 1 (BLOCKER):** SP-24 and ADR-025 do not define equivalent GitHub Actions and GitLab CI workflows across all three repositories.
- **Req 2 (BLOCKER):** Neither specifies the six-endpoint backend acceptance check, DEV-to-LTS promotion, GHCR push, or both-CI execution.
- **Req 3 (BLOCKER):** Neither specifies frontend DEV-to-LTS promotion, GHCR push, or both-CI execution.
- **Req 4 (BLOCKER):** Both discuss Ansible production deployment generally, but neither specifies a separate prod inventory deploying LTS tags to `<PROD_TARGET_IP>`.
- **Req 5 (HIGH):** SP-24 calls out environment-specific configuration; ADR-025 identifies inventory and environment variables generally. Neither defines the complete dev/prod separation across inventories, Vault, `.env`, Compose, and image tags.
- **Req 6 (HIGH):** Both refer to an existing Compose/nginx topology, but neither defines the required per-environment L4 subdomains and host-port routing.
- **Req 7 (HIGH):** SP-24 calls for CA-valid production TLS and refers to dev/staging self-signed TLS; ADR-025 explicitly states the CA-signed production versus self-signed dev/staging distinction. Covered by ADR-025.
- **Req 8 (HIGH):** Both recommend Vault or protected CI secrets, but neither specifies separate prod/dev Vault files or whether the operator password is shared.
- **Req 9 (HIGH):** Both recommend rollback to a prior known-good immutable image/configuration, but neither requires previous-LTS-to-LTS rollback in playbooks.
- **Req 10 (HIGH):** Both mention health checks and monitoring generally, but not container `HEALTHCHECK`s, LB upstream health, and externally reachable `/health` per service.
- **Req 11 (HIGH):** Both mention controlled migrations and persistent data, but do not define separate dev/prod Supabase Cloud projects or production schema ownership and entrypoint migration behavior.
- **Req 12 (HIGH):** Neither defines GHCR image visibility or registry credentials.
- **Req 13 (HIGH):** Both refer to protected CI variables, but do not require matching names and independent masked/protected storage on GitHub and GitLab.
- **Req 14 (HIGH):** Both recommend a rollback path, but do not make a production rollback executable from either CI platform.
- **Req 15 (HIGH):** SP-24 mentions SonarQube work generally; neither defines dev-only Sonar or a production scan gate that avoids it.

#### Recommendations
Retain ADR-025's production TLS distinction. Add a prod inventory and LTS-only deployment/rollback contract through ADR-033 and a follow-up amendment to ADR-025. Specify environment and registry policy in a production operations decision before the first production deployment.

### SP-25 / ADR-026 — Environment Variable Management

#### Summary
SP-25 and ADR-026 define a hybrid model: local `.env.example` files, Ansible Vault for server runtime secrets, GitLab CI/CD variables for pipeline secrets, and public `VITE_*` build variables. They document GitLab-only secret storage and Sonar token reachability, and leave environment-secret segregation unresolved. Neither discusses GitHub Actions secret parity or LTS tags.

#### Gaps
- **Req 1 (BLOCKER):** Neither defines equivalent workflows or secret-name parity across GitHub Actions and GitLab CI for all repositories.
- **Req 2 (BLOCKER):** Neither defines the backend acceptance/CD promotion flow.
- **Req 3 (BLOCKER):** Neither defines frontend LTS-tag promotion.
- **Req 4 (BLOCKER):** Neither defines Ansible production deployment of LTS images.
- **Req 5 (HIGH):** Both distinguish local and server configuration, but neither specifies the complete set of separate dev/prod inventories, Vault files, `.env` values, Compose stacks, and image tags.
- **Req 6 (HIGH):** Neither defines the required per-environment L4 subdomains and host ports.
- **Req 7 (HIGH):** Neither defines the production versus dev TLS policy.
- **Req 8 (HIGH):** Both discuss Vault and note environment-secret segregation as open, but do not require separate prod/dev Vault files or settle the operator-password policy.
- **Req 9 (HIGH):** Neither defines LTS-to-previous-LTS rollback.
- **Req 10 (HIGH):** Neither defines the required production health checks.
- **Req 11 (HIGH):** Neither covers production Supabase project separation, migration startup behavior, or ADR-020 production ownership.
- **Req 12 (HIGH):** Neither covers GHCR visibility or credentials.
- **Req 13 (HIGH):** Both specify GitLab masked/protected variables, but not the same names independently configured as masked/protected GitHub Actions secrets.
- **Req 14 (HIGH):** Neither defines a production rollback executable from either CI platform.
- **Req 15 (HIGH):** Both document Sonar connectivity and tokens, but not dev-only Sonar or production gate behavior.

#### Recommendations
Extend the secrets contract to GitHub Actions while preserving the GitLab variable names. Resolve separate prod Vault files and password policy, then document GHCR credentials if production images are private. Add explicit environment gating so production jobs never use the dev Sonar endpoint.

### SP-26 / ADR-027 — Deployment Architecture

#### Summary
SP-26 evaluates reverse-proxy approaches and selects L4 gateway forwarding for dev frontend, API, and Sonar endpoints on distinct host ports. ADR-027 formalizes that topology and the associated client/API routing. These documents describe a dev deployment; they do not establish production subdomains, production TLS policy, or production-only services.

#### Gaps
- **Req 1 (BLOCKER):** Neither defines dual-CI parity.
- **Req 2 (BLOCKER):** Neither defines backend acceptance/CD promotion.
- **Req 3 (BLOCKER):** Neither defines frontend LTS-tag promotion.
- **Req 4 (BLOCKER):** Neither defines Ansible deployment of production LTS images.
- **Req 5 (HIGH):** SP-26 treats staging as future work; neither defines complete dev/prod isolation across all required configuration and image artifacts.
- **Req 6 (HIGH):** Both describe the dev L4 service/port design, but not a production frontend/API topology with Sonar explicitly restricted to the development environment.
- **Req 7 (HIGH):** Both describe gateway/university TLS, but do not explicitly distinguish CA-signed production certificates from optional self-signed dev certificates.
- **Req 8 (HIGH):** Neither defines separate production Vault files or password policy.
- **Req 9 (HIGH):** SP-26 describes reverse-proxy configuration recovery, not LTS application rollback; ADR-027 does not specify production rollback.
- **Req 10 (HIGH):** SP-26 describes an LB health endpoint; neither defines container health checks, upstream health, and externally reachable `/health` endpoints for every service.
- **Req 11 (HIGH):** Both mention external Supabase, but neither defines separate production data projects or migration/ownership requirements.
- **Req 12 (HIGH):** Neither defines GHCR visibility or credentials.
- **Req 13 (HIGH):** Neither defines GitHub/GitLab secret parity.
- **Req 14 (HIGH):** Neither defines rollback execution from either CI platform.
- **Req 15 (HIGH):** Both discuss Sonar reachability to GitLab runners, but not the rule preventing production CI from scanning dev Sonar.

#### Recommendations
Amend ADR-027 with separate dev and production topology, placeholders, prod TLS, and the dev-only Sonar boundary. Keep the existing dev port allocation explicit, and document production routing without copying live hostnames.

### SP-27 / ADR-028 — Quality Gates and Release Versioning

#### Summary
SP-27 and ADR-028 define shared quality-gate criteria, coverage tooling, GitLab scanner jobs, SemVer targets, and image tags in the GitLab registry. They identify CI image-tagging work, but do not specify an equivalent GitHub workflow, GHCR promotion, LTS tags, or production deployment.

#### Gaps
- **Req 1 (BLOCKER):** Both specify GitLab CI jobs only; neither defines equivalent GitHub Actions jobs or parity across tracking, API, and client repositories.
- **Req 2 (BLOCKER):** Both cover quality gates and image publication concepts, but omit the six-endpoint post-dev acceptance check and DEV-to-LTS GHCR promotion in both CIs.
- **Req 3 (BLOCKER):** Both mention frontend image tags, but not DEV-to-LTS promotion to GHCR in both CIs.
- **Req 4 (BLOCKER):** Neither defines Ansible production deployment of LTS tags.
- **Req 5 (HIGH):** Neither defines complete dev/prod inventory, Vault, `.env`, Compose, and image-tag separation.
- **Req 6 (HIGH):** Neither defines the required L4 architecture per environment.
- **Req 7 (HIGH):** Neither defines the production/dev TLS distinction.
- **Req 8 (HIGH):** Neither defines separate production Vault files or operator-password policy.
- **Req 9 (HIGH):** Neither specifies rollback from one LTS tag to the previous LTS tag.
- **Req 10 (HIGH):** Neither defines production container, LB upstream, or service health monitoring.
- **Req 11 (HIGH):** Neither covers Supabase production separation or schema ownership/migration behavior.
- **Req 12 (HIGH):** Both use the GitLab Container Registry contract, not GHCR; neither decides production visibility or credentials.
- **Req 13 (HIGH):** Both specify GitLab Sonar variables, but no matching independently stored GitHub secrets.
- **Req 14 (HIGH):** Neither defines rollback from either CI platform.
- **Req 15 (HIGH):** Both require Sonar scanning and gates, but do not exclude dev Sonar from production CI.

#### Recommendations
ADR-032 must define equivalent workflows and Sonar environment gates. ADR-033 must define the backend acceptance test, backend/frontend LTS promotion, GHCR publication, and production deployment integration. Update ADR-028's registry and tag contract accordingly.

### SP-28 / ADR-029 — Ansible Deployment Strategy

#### Summary
SP-28 and ADR-029 detail Ansible roles, a dev and staging inventory layout, Vault delivery, health gates, and workstation-driven deployment. They define dev rollback procedures, but staging is a skeleton and GitLab CI deployment is deferred. Their described proxy/port assumptions must be reconciled with the selected L4 topology before applying them to production.

#### Gaps
- **Req 1 (BLOCKER):** Both defer deployment automation to workstation execution or a future GitLab job and omit equivalent GitHub/GitLab CI.
- **Req 2 (BLOCKER):** Both include migrations and health gates, but omit six-endpoint acceptance, LTS promotion, GHCR, and dual-CI execution.
- **Req 3 (BLOCKER):** Neither defines frontend LTS promotion.
- **Req 4 (BLOCKER):** Both detail Ansible deployment, but the operational inventory/commands are dev-focused; neither defines a separate production inventory deploying LTS tags to `<PROD_TARGET_IP>`.
- **Req 5 (HIGH):** Both describe dev and staging inventory/Vault structures, but do not specify the complete separate prod configuration and image tags.
- **Req 6 (HIGH):** Both include service routing/ports, but their proxy details are not a complete per-environment L4 design with production subdomains and dev-only Sonar.
- **Req 7 (HIGH):** Both describe certificate handling but do not explicitly set the production CA-signed versus dev self-signed policy.
- **Req 8 (HIGH):** Both describe Vault and a master operator password, but not a separate production Vault/password policy.
- **Req 9 (HIGH):** Both describe rollback to prior stable/immutable images, but do not require previous-LTS rollback for production.
- **Req 10 (HIGH):** Both include Sonar/LB/API health gates; neither establishes container `HEALTHCHECK`s, LB upstream health, and externally reachable `/health` for every service.
- **Req 11 (HIGH):** Both run migrations via container startup and refer to ADR-020, but do not explicitly enforce production Supabase project separation and production schema ownership.
- **Req 12 (HIGH):** Both reference a GitLab registry; neither specifies GHCR image visibility or credentials.
- **Req 13 (HIGH):** Both cover GitLab variables/Vault inputs, but not identical independently stored GitHub secrets.
- **Req 14 (HIGH):** Both document operator-run rollback, not a procedure executable from either CI platform.
- **Req 15 (HIGH):** Both deploy and gate SonarQube, but do not define a dev-only instance or production CI skip/gate behavior.

#### Recommendations
Update ADR-029 after ADR-027 reconciliation. Add explicit `inventories/prod/`, prod Vault handling, LTS-only Ansible inputs, prod rollback, production checks, and CI execution semantics in the appropriate follow-up documentation.

### SP-19 / ADR-020 — Supabase Schema Ownership

#### Summary
SP-19 and ADR-020 assign `auth` and `storage` schemas to Supabase and `public` to the application, and describe dev Supabase CLI and production Supabase Cloud operation. They establish production-aware ownership, but do not require a separate production Cloud project, specify the production migration entrypoint contract, or address CI/CD and deployment requirements.

#### Gaps
- **Req 1 (BLOCKER):** Neither addresses dual-CI parity.
- **Req 2 (BLOCKER):** Neither addresses backend acceptance/CD promotion.
- **Req 3 (BLOCKER):** Neither addresses frontend LTS promotion.
- **Req 4 (BLOCKER):** Neither addresses Ansible production LTS deployment.
- **Req 5 (HIGH):** Both distinguish dev tooling from production Cloud, but do not define all separate inventories, secrets, `.env`, Compose, and image tags.
- **Req 6 (HIGH):** Neither addresses L4 service subdomains or ports.
- **Req 7 (HIGH):** Neither addresses TLS policy.
- **Req 8 (HIGH):** Neither defines production Vault separation or password policy.
- **Req 9 (HIGH):** Neither defines LTS rollback.
- **Req 10 (HIGH):** Neither defines production service health monitoring.
- **Req 11 (HIGH):** Both describe schema ownership and production Supabase Cloud; neither explicitly requires a production Cloud project separate from dev or migration execution via `entrypoint.sh` at container start.
- **Req 12 (HIGH):** Neither addresses GHCR visibility or credentials.
- **Req 13 (HIGH):** Neither addresses CI secrets.
- **Req 14 (HIGH):** Neither defines CI-executable rollback.
- **Req 15 (HIGH):** Neither addresses Sonar reachability or per-environment quality gates.

#### Recommendations
Amend ADR-020 to name the separate production Supabase Cloud project boundary and confirm that the production migration path matches ADR-016's `entrypoint.sh` behavior. Preserve the existing schema-owner boundary.

## Prioritized Gap Register

| ID | Gap | Source docs | Severity | Follow-up |
|----|-----|-------------|----------|-----------|
| G-01 | Equivalent GitHub Actions/GitLab CI workflows, job criteria, and secret-name parity across all three repositories are unspecified. | SP-24–SP-28, ADR-025–ADR-029, SP-19, ADR-020 | BLOCKER | ADR-032 |
| G-02 | Backend post-dev acceptance checks, DEV-to-LTS promotion, GHCR publication, and dual-CI execution are unspecified. | SP-24, SP-27, SP-28, ADR-025, ADR-028, ADR-029 | BLOCKER | ADR-033 |
| G-03 | Frontend DEV-to-LTS promotion, GHCR publication, and dual-CI execution are unspecified. | SP-24, SP-27, SP-28, ADR-025, ADR-028, ADR-029 | BLOCKER | ADR-033 |
| G-04 | A separate production inventory and Ansible deployment of LTS images are unspecified. | SP-24, SP-26, SP-28, ADR-025, ADR-027, ADR-029 | BLOCKER | ADR-033 |
| G-05 | Full dev/prod separation across inventories, Vault, `.env`, Compose, and image tags is incomplete. | SP-24–SP-28, SP-19, ADR-025–ADR-029, ADR-020 | HIGH | Candidate ADR-034; amend ADR-026/029 |
| G-06 | Production L4 subdomains/ports and the dev-only Sonar boundary are not defined. | SP-26, SP-28, ADR-027, ADR-029 | HIGH | Candidate ADR-034; amend ADR-027 |
| G-07 | The production CA-signed versus dev self-signed TLS distinction is not consistently carried through all deployment docs. | SP-26, SP-28, ADR-027, ADR-029 | HIGH | Candidate ADR-034; amend ADR-025/027 |
| G-08 | Separate production Vault files and the operator-password policy are unresolved. | SP-25, SP-28, ADR-026, ADR-029 | HIGH | Candidate ADR-034; amend ADR-026/029 |
| G-09 | Production rollback to the previous LTS tag is not defined. | SP-24, SP-26, SP-28, ADR-025, ADR-027, ADR-029 | HIGH | ADR-033; amend ADR-025/029 |
| G-10 | Required container, LB upstream, and externally reachable per-service health checks are incomplete. | SP-24, SP-26, SP-28, ADR-025, ADR-027, ADR-029 | HIGH | Candidate ADR-034; amend ADR-029 |
| G-11 | Production Supabase project separation and the `entrypoint.sh` migration contract are incomplete. | SP-19, ADR-020, SP-24, SP-28, ADR-025, ADR-029 | HIGH | Candidate ADR-034; amend ADR-020 |
| G-12 | GHCR production image visibility and (if private) cross-CI credentials are undecided. | SP-24, SP-27, SP-28, ADR-025, ADR-028, ADR-029 | HIGH | ADR-033 and candidate ADR-034 |
| G-13 | Identical secret names and independent masked/protected storage on both CI platforms are not specified. | SP-25, SP-27, SP-28, ADR-026, ADR-028, ADR-029 | HIGH | ADR-032; amend ADR-026 |
| G-14 | Production rollback is not documented as executable from either CI platform. | SP-24, SP-28, ADR-025, ADR-029 | HIGH | ADR-032/033 |
| G-15 | Production Sonar gate behavior does not prevent scans against the dev-only SonarQube instance. | SP-25–SP-28, ADR-026–ADR-029 | HIGH | ADR-032; candidate ADR-034 |

## Recommendation Summary
The following new documents are required to close BLOCKER gaps before the Dec 6 deadline:

1. ADR-032 — Dual-CI Architecture.
2. ADR-033 — CD Pipeline & LTS Tagging.
3. Candidate ADR-034 — Production Environment Separation & Operations, if the team wants the production-only decisions in one record. This is a recommendation, not an approved scope change.

The following existing documents require amendments in separate post-Dec 6 tickets:

1. ADR-027 — Production Deployment Addendum, including prod L4 routing and the dev-only Sonar boundary.
2. ADR-025 and ADR-029 — Separate production inventory, LTS deployment/rollback, and production health gates.
3. ADR-026 — Cross-CI secret parity and production Vault separation/password policy.
4. ADR-028 — GHCR tag/publicity contract and environment-specific Sonar gates.
5. ADR-020 — Explicit separate production Supabase Cloud project and migration startup contract.

## Decision
Treat dual-CI parity and backend/frontend LTS promotion as Dec 6 blockers requiring ADR-032 and ADR-033. Do not treat production as ready until the HIGH gaps are resolved. Production registry visibility, Vault password policy, production service routing, and the scope/timing of a possible ADR-034 remain team decisions.

## Date
2026-12-02

## References
- [SP-24: Cloud Deployment with Ansible](SP-24-Cloud-Deployment-With-Ansible)
- [SP-25: Environment Variable Management](SP-25-Environment-Variable-Management)
- [SP-26: Deployment Architecture](SP-26-Deployment-Architecture)
- [SP-27: Quality Gates and Release Versioning](SP-27-Quality-Gates-And-Release-Versioning)
- [SP-28: Ansible Deployment Strategy](SP-28-Ansible-Deployment-Strategy)
- [SP-19: Supabase Auth Schema Ownership](SP-19-Supabase-Schema-Ownership)
- [ADR-025: Cloud Deployment with Ansible](../../Architecture/ADR/ADR-025-Cloud-Deployment-With-Ansible)
- [ADR-026: Environment Variable Management](../../Architecture/ADR/ADR-026-Environment-Variable-Management)
- [ADR-027: Deployment Architecture](../../Architecture/ADR/ADR-027-Deployment-Architecture)
- [ADR-028: Quality Gates and Release Versioning](../../Architecture/ADR/ADR-028-Quality-Gates-And-Release-Versioning)
- [ADR-029: Ansible Deployment Strategy](../../Architecture/ADR/ADR-029-Ansible-Deployment-Strategy)
- [ADR-020: Database Topology and Schema Ownership](../../Architecture/ADR/ADR-020-Database-Topology-and-Schema-Ownership)
- [ADR-016: Containerization](../../Architecture/ADR/ADR-016-Containerization)
