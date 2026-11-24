---
title: ADR-026-Environment-Variable-Management
---
# ADR-026: Environment Variable Management

## Status
Accepted

## Date
2026-11-24

## Context
Qatu Marketplace uses containerized services orchestrated via Docker Compose, isolated network tiers, an nginx reverse proxy/TLS boundary (ADR-016, ADR-018), and automated deployment to an Ubuntu VM via Ansible (ADR-025). The infrastructure domain is `codigorotosa.devops.jala.edu`, and a self-hosted SonarQube instance must be publicly reachable by GitLab.com shared runners for static code analysis.

Managing configuration across local developer workstations, GitLab CI/CD runners, and the cloud server requires a clear boundary between non-sensitive configuration and secrets. Hardcoded secrets in version control, unmasked tokens in CI logs, and secrets baked into client bundles create critical security vulnerabilities. A unified strategy must govern scoping, naming, injection, encryption at rest, and rotation across all operational environments.

## Decision
Adopt a **hybrid environment variable and secrets management strategy** utilizing Ansible Vault for host deployment, GitLab CI/CD Variables for pipeline execution, and `.env.example` templates for local development.

- **Variable scoping and storage:**
  - *Local development:* Developers copy gitignored `.env` files from committed `.env.example` templates containing safe defaults.
  - *CI/CD pipelines:* Pipeline credentials (`CI_REGISTRY_*`, `SONAR_TOKEN`, `ANSIBLE_VAULT_PASSWORD`) are configured as Masked and Protected variables in GitLab CI/CD project settings.
  - *Server runtime:* Production secrets are encrypted at rest in `group_vars/all/vault.yml` using Ansible Vault. Playbooks decrypt variables into `/opt/qatu/.env` with strict `0600` file permissions on the target host.
  - *Client bundles:* Variables prefixed with `VITE_` are recognized as public build-time values embedded in static assets. Secrets must never use the `VITE_` prefix.
- **Naming standards:**
  - Prefix application runtime configuration and secrets with `QATU_` (e.g., `QATU_DB_HOST`, `QATU_JWT_SECRET`).
  - Prefix SonarQube integration variables with `SONAR_` (`SONAR_TOKEN`, `SONAR_HOST_URL`).
  - Prefix Ansible Vault encrypted YAML variables with `vault_` (e.g., `vault_postgres_password`).
- **SonarQube token management:**
  - Issue project analysis tokens within SonarQube and store them as masked `SONAR_TOKEN` variables in GitLab CI.
  - Direct `SONAR_HOST_URL` to the public reverse-proxied endpoint on `codigorotosa.devops.jala.edu` (exact route confirmed in SP-26 / ADR-027) to enable analysis from GitLab shared runners.
  - Rotate SonarQube tokens every 90 days or immediately upon personnel or credential changes.
- **Ansible Vault key distribution:**
  - Distribute the vault encryption password out-of-band via an encrypted team password manager (Bitwarden or KeePassXC).
  - Store locally at `~/.vault-pass-qatu` (`chmod 0600`) and configure `vault_password_file` in local `ansible.cfg`.
  - Pass to CI execution via a masked, protected `ANSIBLE_VAULT_PASSWORD` variable without echoing or persisting in runner logs.
- **Rotation and incident response:**
  - Execute scheduled rotations by updating `vault.yml`, committing ciphertext, and rerunning deployment playbooks with container restarts (`docker compose up -d --force-recreate`).
  - On suspected credential compromise, immediately revoke upstream tokens, rotate vault/CI variables, redeploy, and invalidate user sessions per ADR-012.

The decision is based on [SP-25: Environment Variable Management](../../Methodology/Spikes-and-PoC/SP-25-Environment-Variable-Management).

## Consequences

### Positive
- Zero secrets committed to Git repositories or baked into Docker container images.
- Secrets are encrypted at rest in the repository via Ansible Vault, keeping infrastructure configuration in sync with code.
- GitLab CI/CD masking prevents credential leakage in pipeline logs.
- Clear separation between public client build arguments (`VITE_*`) and private backend secrets (`QATU_*`).
- Secure public reachability of SonarQube enables GitLab.com shared runner integration without exposing private database or host management ports.

### Negative
- Team operators must securely synchronize and safeguard the Ansible Vault password.
- Manual coordination is required to update secrets across GitLab CI settings and Ansible Vault.
- Dual maintenance of `.env.example` templates and encrypted vault variables.

### Neutral
- Local developer onboarding workflow remains standard: clone, copy `.env.example` to `.env`, and start services.

## Alternatives Considered
- **Extended status quo (.env files + GitLab CI variables):** Rejected because server secrets would lack encryption at rest in version control, and manual transfers to the VM risk configuration drift and credential exposure.
- **External secret manager (HashiCorp Vault / Infisical / Doppler):** Rejected due to operational complexity and unnecessary infrastructure overhead for a 3-person team on a single VM.
- **SaaS SonarCloud tokens:** Rejected because self-hosting SonarQube on the team VM is a project requirement, and it does not address application secret management.

## References
- [SP-25: Environment Variable Management](../../Methodology/Spikes-and-PoC/SP-25-Environment-Variable-Management)
- [ADR-012: Auth Session (HttpOnly Cookies)](ADR-012-Auth-Session-HttpOnly)
- [ADR-018: DevOps Topology](ADR-018-DevOps-Topology)
- [ADR-025: Cloud Deployment with Ansible](ADR-025-Cloud-Deployment-With-Ansible)
- [SP-24: Cloud Deployment with Ansible](../../Methodology/Spikes-and-PoC/SP-24-Cloud-Deployment-With-Ansible)
