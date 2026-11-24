---
title: ADR-029-Ansible-Deployment-Strategy
---
# ADR-029: Ansible Deployment Strategy

## Status
Accepted

## Date
2026-11-24

## Context
Qatu Marketplace uses containerized microservices and a team-managed reverse proxy (ADR-016, ADR-018, ADR-027) scheduled for deployment to an authorized Ubuntu LTS VM (`codigorotosa.devops.jala.edu`, IP arriving 2026-11-25/26). ADR-025 established the high-level policy: configure the VM via Ansible, install Docker Engine via `apt` (rejecting snap), deploy immutable pinned release images without building on the target host, inject secrets through Ansible Vault, enforce ordered migrations and health checks, and roll back by redeploying the prior known-good image.

Subsequent spikes and ADRs confirmed the hybrid secret strategy (ADR-026), the `qatu-edge` reverse proxy and path-based SonarQube contract under `/sonar/` (ADR-027), and the shared "Qatu Way" Quality Gate and target release tags `api:v2.1.0` and `client:v2.0.0` (ADR-028).

This ADR refines ADR-025 and does not override it. Where the two conflict, ADR-025 wins. This decision defines the concrete execution mechanics, role decomposition, inventory layout, certificate delivery, idempotency controls, and rollback operations for the `devops/tracking` repository.

## Decision
Adopt a **role-based modular Ansible structure combined with target-side Docker Compose orchestration**, managed via **workstation-driven execution** and validated against strict linting and idempotency criteria.

- **Role decomposition:**
  The deployment is partitioned into seven distinct roles executed sequentially:
  - `common`: Configures base Ubuntu packages, creates the `qatu` system user and group, and provisions the `/opt/qatu` directory tree.
  - `docker`: Installs Docker Engine and the Docker Compose v2 plugin via official Docker `apt` repositories (no snap).
  - `reverse-proxy`: Provisions the external `qatu-edge` network, copies TLS certificates, renders nginx configuration, and launches the `lb` container on host ports 80 and 443.
  - `sonarqube`: Templates Compose for `sonarqube:10.7-community` on `qatu-edge` with `SONAR_WEB_CONTEXT=/sonar`, starts the service, and verifies the "Qatu Way" gate.
  - `qatu-rabbitmq`: Templates Compose for `rabbitmq:4.1-management-alpine` on the internal `back-end` network without host port publishing.
  - `qatu-api`: Renders `/opt/qatu/.env` with `0600` permissions via Ansible Vault, manages `qatu-net`, starts the backend (`v2.1.0`), runs migrations via container entrypoint, and waits for `/healthz`.
  - `qatu-client`: Joins `qatu-edge` and `qatu-net`, templates Compose for the frontend (`v2.0.0`), and starts client nginx proxying `/v1/*` to `api:3000`. Per ADR-018 and ADR-027, the `lb` reverse proxy forwards `/v1/*` traffic directly to `client:8080`, and the `client` container's nginx proxies `/v1/*` to `api:3000` across `qatu-net`.

- **Quality gate provisioning:**
  Adopt a documented mandatory manual operator step combined with an automated playbook pre-flight verification task. Due to SonarQube 10.x requiring interactive admin password changes on first startup, the operator configures the "Qatu Way" gate per ADR-028 via the web interface. An Ansible task in the playbook queries `GET /sonar/api/qualitygates/show?name=Qatu%20Way` and halts deployment if the gate is absent.

- **Certificate delivery mechanism:**
  University-issued CA certificates (`fullchain.pem` and `privkey.pem`) are stored as whole-file Ansible Vault-encrypted assets under `roles/reverse-proxy/files/vault-fullchain.pem` and `vault-privkey.pem`. Playbooks copy and decrypt these files to `/opt/qatu/certs/` with mode `0640` and ownership `root:qatu`.

- **Execution model:**
  Adopt workstation-driven execution by team operators. Playbooks are run locally via `ansible-playbook -i inventories/dev/hosts.yml playbooks/deploy.yml --vault-password-file ~/.vault-pass-qatu`. GitLab CI manual deployment execution is documented as a post-lab enhancement. Direct on-server execution is rejected due to bootstrapping circularity.

- **Static analysis and linting gates:**
  All changes to playbooks and roles must pass `ansible-lint --profile production` and `yamllint .` without errors. Syntax validation (`--syntax-check`) and inventory validation (`--list`) must pass before changes are committed.

- **Idempotency guarantee:**
  All tasks must utilize declarative state modules (`apt`, `file`, `template`, `copy`, `docker_network`, `docker_compose_v2`). A second consecutive run of the deployment playbook against a converged host must report zero changed tasks (`changed=0`).

- **Rollback procedures:**
  - *Configuration failure:* Revert local tracking Git commit to the prior green commit and re-run `playbooks/deploy.yml`.
  - *Application failure:* Revert image tag variables in `group_vars/all.yml` to the prior immutable release tag and re-run the targeted role (`--tags qatu-api` or `--tags qatu-client`).

- **Staging extension:**
  The `inventories/staging/` inventory hierarchy is defined as a forward-compatible skeleton but declared strictly out of scope until the university confirms secondary DNS hostname allocation and TLS certificates.

The decision is based on [SP-28: Ansible Deployment Strategy](../../Methodology/Spikes-and-PoC/SP-28-Ansible-Deployment-Strategy).

## Consequences

### Positive
- Strict separation of operational concerns across dedicated Ansible roles.
- Preserves full dev/prod container topology parity without maintaining complex standalone IaC.
- Eliminates cleartext secret exposure in Git or execution logs (`no_log: true` on `.env` generation).
- Guaranteed idempotency and automated syntax verification prevent configuration drift.
- Fast rollback mechanisms for both configuration and container image defects.

### Negative
- Operators must securely manage and synchronize the master Vault password; losing the password requires re-encrypting all secrets and rotating credentials across providers.
- Relying on target-side Compose orchestration couples the deployment to the `community.docker` collection and Compose file specification versioning.
- The single VM deployment represents a single point of failure (SPOF) with no high-availability redundancy.
- TLS certificate rotation is a manual operational task requiring playbook re-execution following new certificate placement.
- The first SonarQube scan establishes the initial baseline; New Code quality gate conditions under "Previous Version" leakage only evaluate changes starting from the second release tag.

## Alternatives Considered
- **Single monolithic playbook:** Rejected due to tight coupling, lack of granular tag targeting, and poor long-term maintainability.
- **Publishing an Ansible Collection to Galaxy:** Rejected because packaging overhead and semantic versioning provide no value for a 1-week laboratory deployment.
- **Fully automated SonarQube API bootstrapping:** Rejected because SonarQube 10.x enforces interactive first-login password changes, making fully scripted API token generation fragile and error-prone.
- **Uncommitted workstation-local certificate paths:** Rejected because it causes file path inconsistency across multiple operators and CI environments.

## References
- [SP-28: Ansible Deployment Strategy](../../Methodology/Spikes-and-PoC/SP-28-Ansible-Deployment-Strategy)
- [ADR-016: Containerization](ADR-016-Containerization)
- [ADR-018: DevOps Topology](ADR-018-DevOps-Topology)
- [ADR-020: Database Topology and Schema Ownership](ADR-020-Database-Topology-and-Schema-Ownership)
- [ADR-025: Cloud Deployment with Ansible](ADR-025-Cloud-Deployment-With-Ansible)
- [ADR-026: Environment Variable Management](ADR-026-Environment-Variable-Management)
- [ADR-027: Deployment Architecture](ADR-027-Deployment-Architecture)
- [ADR-028: Quality Gates and Release Versioning](ADR-028-Quality-Gates-And-Release-Versioning)
- [DevOps Architecture](../DevOps)
