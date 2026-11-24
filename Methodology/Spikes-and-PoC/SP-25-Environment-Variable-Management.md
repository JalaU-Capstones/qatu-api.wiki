---
title: SP-25-Environment-Variable-Management
---
# Spike SP-25: Environment Variable Management

## Objective
Define a consistent, secure environment variable and secrets management strategy across local development, GitLab CI/CD pipelines, Ansible server provisioning, and SonarQube analysis for Qatu Marketplace.

## Timebox
- Date: 2026-11-24
- Scope: Variable scoping, naming standards, encryption at rest, pipeline masking, SonarQube token lifecycle, and credential rotation procedures.

## Participants
- Gabriel Mamani (@Gadrlee)
- Alejandro Botina (@CodeWithBotinaOficial)
- Agustín Mounier (@agusmounier)

## Context
Qatu Marketplace comprises client and API services running in Docker Compose behind a team-managed nginx reverse proxy (ADR-016, ADR-018) deployed to an Ubuntu VM via Ansible (ADR-025). The host domain is `codigorotosa.devops.jala.edu`. GitLab.com shared runners execute CI pipelines and need to reach a self-hosted SonarQube instance exposed publicly via this reverse proxy. Server IP provisioning is scheduled for 2026-11-25/26 (initially dev environment). Secrets must never be committed to Git, baked into container images, or printed in logs.

## Options Considered

### Option 1 — .env files + GitLab CI/CD variables (status quo extended)
- **Pros:** Minimal tooling overhead; developers and CI runners use existing `.env` conventions.
- **Cons:** Server secrets lack encryption at rest in repository control; manual file transfers to the VM cause drift and risk credential exposure.

### Option 2 — Ansible Vault (server) + GitLab CI/CD variables (CI) + .env.example (local) — HYBRID
- **Pros:** Encrypts production secrets at rest within version-controlled Ansible playbooks; GitLab CI variables remain isolated and masked; local development uses tracked `.env.example` templates; avoids external infrastructure dependencies for a 3-person team.
- **Cons:** Requires secure distribution and management of the Ansible Vault password across the three operators and CI.

### Option 3 — External secret manager (HashiCorp Vault / Doppler / Infisical)
- **Pros:** Centralized secret store, automated leasing, dynamic credentials, and unified audit trail.
- **Cons:** Substantial operational overhead, additional network infrastructure or paid SaaS dependency, unnecessary complexity for a single-VM deployment.

### Option 4 — SonarCloud-managed tokens only (SaaS alternative)
- **Pros:** Offloads SonarQube hosting, reverse proxy configuration, and public token ingress management.
- **Cons:** Violates course requirement to host and expose SonarQube on the team VM; does not address application runtime or deployment secrets.

## Investigation

### Findings
1. **Variable scoping and ownership:** Configuration variables fall into distinct scopes with strict isolation:

   | Category | Target Scope | Storage & Injection Mechanism | Example Variables |
   |---|---|---|---|
   | Local Development | Developer Workstation | Uncommitted `.env` copied from committed `.env.example` | `PORT`, `NODE_ENV=development`, local mock URLs |
   | CI/CD Pipeline | GitLab Shared Runners | GitLab Project CI/CD Variables (Masked, Protected) | `CI_REGISTRY_USER`, `CI_REGISTRY_PASSWORD`, `SONAR_TOKEN`, `ANSIBLE_VAULT_PASSWORD` |
   | Server Runtime | Cloud VM Host | Ansible Vault (`group_vars/all/vault.yml`) decrypted to `/opt/qatu/.env` (mode `0600`) | `POSTGRES_PASSWORD`, `SUPABASE_JWT_SECRET`, `RABBITMQ_DEFAULT_PASS` |
   | Frontend Build | Client Bundle | Docker build arguments injected at build time | `VITE_API_URL` |
   | Quality Analysis | SonarQube / GitLab CI | SonarQube Project Token mapped to GitLab CI variable | `SONAR_TOKEN`, `SONAR_HOST_URL` |

2. **Naming conventions:**
   - Application runtime variables use the `QATU_` prefix (e.g., `QATU_DB_HOST`, `QATU_DB_PASSWORD`, `QATU_JWT_SECRET`).
   - SonarQube variables use the `SONAR_` prefix (`SONAR_TOKEN`, `SONAR_HOST_URL`).
   - Ansible Vault encrypted variables use the `vault_` prefix in YAML files (e.g., `vault_postgres_password`), mapped to target env names during template rendering.
   - Frontend variables exposed to the browser MUST use the `VITE_` prefix (`VITE_API_URL`).

3. **Public `VITE_*` build arguments vs. runtime secrets split:**
   - Vite bakes all `VITE_*` variables directly into static JavaScript bundles at build time (`npm run build`). These values are readable by any client inspecting browser source and MUST NOT contain secrets (no private keys, database passwords, or privileged tokens).
   - Backend runtime secrets (`QATU_*`, `POSTGRES_*`) are injected at container execution via Compose `env_file` or system environment and remain strictly within server and container network boundaries.

4. **SonarQube token lifecycle and reachability:**
   - A dedicated project analysis token is generated per project in SonarQube.
   - The token is saved in GitLab CI/CD Project Settings as a Masked, Protected variable `SONAR_TOKEN`.
   - `SONAR_HOST_URL` points to the public reverse-proxied endpoint (`https://sonarqube.codigorotosa.devops.jala.edu` or path equivalent under `codigorotosa.devops.jala.edu`, exact route decided in SP-26), allowing GitLab.com shared runners to submit scan reports without VPN access.
   - Token rotation cadence is scheduled every 90 days or immediately upon team member departure or suspected compromise.

5. **Ansible Vault password distribution:**
   - The Ansible Vault encryption key is shared among the three operators out-of-band via a shared password manager vault (Bitwarden or KeePassXC).
   - Operators store the password locally at `~/.vault-pass-qatu` (permissions `0600`) and set `vault_password_file = ~/.vault-pass-qatu` in their local `ansible.cfg` (gitignored).
   - In GitLab CI, `ANSIBLE_VAULT_PASSWORD` is injected as a masked, protected variable, written to a temporary file during playbook execution, and deleted in a post-execution trap. It is never logged or checked into Git.

6. **Rotation procedure and incident response:**
   - *Scheduled rotation:* Update the secret in `group_vars/all/vault.yml` using `ansible-vault edit`, commit the updated ciphertext, and run the Ansible deployment playbook to rewrite `/opt/qatu/.env` and reload services via `docker compose up -d --force-recreate`.
   - *Incident response (compromise):*
     1. Invalidate compromised credential at provider or target service (e.g., revoke SonarQube token, reset database password).
     2. Update GitLab CI/CD variables and/or re-encrypt Ansible Vault values.
     3. Trigger Ansible redeployment to push updated `.env` and restart containers.
     4. Invalidate active user sessions per ADR-012 if auth secrets or JWT keys are affected.
     5. Conduct post-incident log review to evaluate exposure window.

7. **Open questions:**
   - Exact reverse proxy route shape (`sonarqube.codigorotosa.devops.jala.edu` vs `codigorotosa.devops.jala.edu/sonarqube`) will be finalized in SP-26 / ADR-027.
   - Determination of pre-prod environment secrets segregation once the server IP arrives on 2026-11-25/26.

## Recommendation
Adopt **Option 2 (Hybrid: Ansible Vault for server secrets, GitLab CI/CD variables for pipelines, and .env.example for local development)** adhering to the variable scoping table, naming rules, build/runtime split, and distribution procedures documented in Findings 1-6.

This recommendation serves as the basis for [ADR-026: Environment Variable Management](../../Architecture/ADR/ADR-026-Environment-Variable-Management).

## Decision
**Accepted.** See ADR-026.

## Date
2026-11-24

## References
- [ADR-026: Environment Variable Management](../../Architecture/ADR/ADR-026-Environment-Variable-Management)
- [ADR-012: Auth Session (HttpOnly Cookies)](../../Architecture/ADR/ADR-012-Auth-Session-HttpOnly)
- [ADR-018: DevOps Topology](../../Architecture/ADR/ADR-018-DevOps-Topology)
- [ADR-025: Cloud Deployment with Ansible](../../Architecture/ADR/ADR-025-Cloud-Deployment-With-Ansible)
- [SP-24: Cloud Deployment with Ansible](SP-24-Cloud-Deployment-With-Ansible)
