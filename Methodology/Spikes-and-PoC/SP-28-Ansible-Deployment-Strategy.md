---
title: SP-28-Ansible-Deployment-Strategy
---
# Spike SP-28: Ansible Deployment Strategy

## Objective
Define the concrete Ansible role architecture, repository file layout, inventory structure, secret injection flow, certificate delivery mechanism, execution model, idempotency guarantees, healthcheck gating order, and rollback procedures for deploying Qatu Marketplace to an authorized Ubuntu LTS VM.

## Timebox
- Date: 2026-11-24
- Scope: Refinement of ADR-025 deployment strategy for the dev server (`codigorotosa.devops.jala.edu`, IP expected 2026-11-25/26). Playbook code authoring is scoped to the `devops/tracking` repository.

## Participants
- Gabriel Mamani (@Gadrlee)
- Alejandro Botina (@CodeWithBotinaOficial)
- Agustín Mounier (@agusmounier)

## Context
ADR-025 established the binding foundation for infrastructure automation: deploy to an authorized Ubuntu LTS VM using Ansible, install Docker Engine via `apt` (not snap), deploy pinned immutable images without building on the target host, manage secrets via Ansible Vault or protected CI variables, order migrations and healthchecks, and execute rollbacks by redeploying prior known-good images. ADR-026 defined the hybrid secret management strategy (`group_vars/all/vault.yml` rendered to `/opt/qatu/.env` with `0600` permissions). ADR-027 established the team-managed reverse proxy on `qatu-edge`, path-based routing for SonarQube (`/sonar/`), and certificate placement at `/opt/qatu/certs/`. ADR-028 defined the shared "Qatu Way" Quality Gate and target release tags (`qatu-api:v2.1.0` and `qatu-client:v2.0.0`).

This spike refines ADR-025 into concrete deployment mechanics for implementation in `devops/tracking`.

## Options Considered

### Option A — Single monolithic playbook per server (all tasks inline)
- **Pros:** Lowest initial file count; all sequential tasks visible in one file.
- **Cons:** High coupling between unrelated service lifecycles; difficult to isolate testing or run selective tags; violates Ansible best practices; poor maintainability as services expand.

### Option B — Role-based modular structure (Recommended)
- **Pros:** Clear separation of concerns; each service lifecycle (base host, Docker engine, reverse proxy, SonarQube, backend API, broker, frontend) is encapsulated within its own role with dedicated tasks, handlers, defaults, and templates; supports targeted tag execution (`--tags`); aligns with Ansible Galaxy standards.
- **Cons:** Requires managing multiple directory hierarchies and variable precedence rules.

### Option C — Ansible Collection published to Galaxy
- **Pros:** Maximum packaging reusability across unrelated projects and organizations.
- **Cons:** Heavy release overhead, semantic versioning of collections, and Galaxy namespace setup that provides negligible benefit for a single capstone project during a 1-week laboratory.

### Option D — Docker Compose rendered by Ansible + `docker compose pull && up` on target (Recommended in combination with Option B)
- **Pros:** Leverages battle-tested Compose topologies from ADR-016 and ADR-018; Ansible manages host prerequisites, directories, rendered configuration, and secret files, while delegating container orchestration to `community.docker.docker_compose_v2`; avoids rebuilding containers on target.
- **Cons:** Requires the target host to have the modern Docker Compose v2 plugin installed and configured.

## Investigation

### Findings

1. **Role layout and responsibility matrix:**
   The deployment is decomposed into seven modular roles, executed in strict dependency order:
   - `common`: Configures base OS prerequisites, system packages (`curl`, `ca-certificates`, `gnupg`), system users and groups (ensuring the `qatu` system group and user exist), and creates the `/opt/qatu` base directory tree (`/opt/qatu/certs`, `/opt/qatu/compose`, `/opt/qatu/data`).
   - `docker`: Installs Docker Engine and the Docker Compose v2 plugin via official Docker `apt` repositories (strictly rejecting snap packages per ADR-025), configures daemon options, and ensures the Docker service is enabled and active.
   - `reverse-proxy`: Creates the external `qatu-edge` Docker bridge network, transfers TLS certificates to `/opt/qatu/certs/`, templates `/opt/qatu/compose/docker-compose.lb.yml` and nginx configurations, and runs `lb` exposing only host ports 80 and 443.
   - `sonarqube`: Templates `/opt/qatu/compose/docker-compose.sonar.yml` referencing pinned `sonarqube:10.7-community`, attaches the container to `qatu-edge`, injects `SONAR_WEB_CONTEXT=/sonar`, starts the service, and verifies the "Qatu Way" Quality Gate.
   - `qatu-rabbitmq`: Templates `/opt/qatu/compose/docker-compose.rabbitmq.yml` referencing `rabbitmq:4.1-management-alpine`, creates internal `back-end` network, and starts broker without exposing host ports.
   - `qatu-api`: Decrypts Vault secrets and renders runtime variables to `/opt/qatu/.env` (mode `0600`), creates `qatu-net` bridge, templates `/opt/qatu/compose/docker-compose.api.yml` with pinned image `registry.gitlab.com/jala-university1/cohort-5/es.cssd-245.ga.t2.26.m2/sd/group-b/grupo-2/api:latest` (`v2.1.0`), runs migrations via container entrypoint, and waits for `/healthz`.
   - `qatu-client`: Templates `/opt/qatu/compose/docker-compose.client.yml` with pinned image `registry.gitlab.com/jala-university1/cohort-5/es.cssd-245.ga.t2.26.m2/sd/group-b/grupo-2/client:latest` (`v2.0.0`), joins `qatu-edge` and `qatu-net`, proxies `/v1/*` to `api:3000`, and starts the frontend.

   Summary of structural ownership:
   - Creates `qatu-edge` network: `reverse-proxy`.
   - Renders runtime `.env`: `qatu-api` (with shared secrets from Vault).
   - Copies TLS certificates: `reverse-proxy`.
   - Executes `docker compose`: each application role (`reverse-proxy`, `sonarqube`, `qatu-rabbitmq`, `qatu-api`, `qatu-client`) manages its specific Compose stack.

2. **File tree for `devops/tracking` repository:**
   The repository organization adheres to standard Ansible structure:
   ```text
   ansible.cfg
   .ansible-lint
   .yamllint
   README.md
   requirements.yml
   inventories/
     dev/
       hosts.yml
       group_vars/
         all.yml
         all/
           vault.yml
     staging/
       hosts.yml
       group_vars/
         all.yml
         all/
           vault.yml
   playbooks/
     deploy.yml
   roles/
     common/
       defaults/
       tasks/
     docker/
       defaults/
       tasks/
     reverse-proxy/
       defaults/
       files/
       handlers/
       tasks/
       templates/
     sonarqube/
       defaults/
       tasks/
       templates/
     qatu-rabbitmq/
       defaults/
       tasks/
       templates/
     qatu-api/
       defaults/
       tasks/
       templates/
     qatu-client/
       defaults/
       tasks/
       templates/
   scripts/
     vault-pass-helper.sh
     check-prerequisites.sh
   ```

3. **Secret flow end-to-end:**
   Secrets follow the strict path defined in ADR-026:
   - The operator stores the master vault password in `~/.vault-pass-qatu` with permissions `0600`.
   - Variables are edited using:
     `ansible-vault edit inventories/dev/group_vars/all/vault.yml --vault-password-file ~/.vault-pass-qatu`
   - Playbook execution decrypts variables (`vault_postgres_password`, `vault_supabase_jwt_secret`, `vault_rabbitmq_password`) in memory on the operator machine.
   - The `qatu-api` role executes an `ansible.builtin.template` task rendering `/opt/qatu/.env` on the target host with ownership `root:qatu` and permissions `0600`. The template task enforces `no_log: true` to prevent secret exposure in execution logs.
   - Compose services load environment variables via `env_file: /opt/qatu/.env`, injecting them into container processes.
   - *Password loss recovery:* If the Vault password is lost, encrypted ciphertext cannot be decrypted. The recovery procedure requires generating a new encryption password, updating `~/.vault-pass-qatu`, recreating `vault.yml` from known credentials (or resetting third-party service tokens), and running `ansible-vault encrypt`.

4. **Quality Gate provisioning decision:**
   SonarQube Community Edition 10.x enforces an interactive administrator password change upon initial launch before enabling regular Web API administration tokens. Scripting this bootstrap transition via Ansible `uri` tasks is fragile, version-dependent, and prone to timing race conditions during initial container startup.
   - *Decision:* Adopt a **documented mandatory manual operator step** combined with an **automated Ansible gating pre-flight check**.
   - *Workflow:*
     1. The `sonarqube` role deploys SonarQube and waits for service health (`http://127.0.0.1:9000/sonar/api/system/status` returning `UP`).
     2. Operator logs into `https://codigorotosa.devops.jala.edu/sonar/`, updates the initial default admin credentials, creates the "Qatu Way" gate, configures conditions per ADR-028, and sets it as default (or assigns it to projects).
     3. An Ansible task in the playbook queries the SonarQube API:
        ```yaml
        - name: Verify "Qatu Way" Quality Gate exists
          ansible.builtin.uri:
            url: "http://127.0.0.1:9000/sonar/api/qualitygates/show?name=Qatu%20Way"
            method: GET
            user: "{{ sonarqube_admin_user }}"
            password: "{{ vault_sonarqube_admin_password }}"
            force_basic_auth: true
            status_code: 200
          register: qatu_gate_check
          until: qatu_gate_check.status == 200
          retries: 3
          delay: 5
        ```
     4. If the gate does not exist, the task fails immediately, halting deployment before client or CI pipelines attempt scans.

5. **Certificate delivery mechanism:**
   - *Evaluation:*
     - Workstation uncommitted file path: Relies on ad-hoc local files on operator machines; fails if teammates run playbooks from different workstations or CI runners.
     - Base64 string in `vault.yml`: Inefficient for binary or PEM data; clutters YAML; risks newline formatting errors.
     - Vault-encrypted files in repository (`roles/reverse-proxy/files/vault-fullchain.pem` and `vault-privkey.pem`): Keeps certificates version-controlled, encrypted at rest, and identical across all authorized operators.
   - *Decision:* Store the CA certificates as **Ansible Vault-encrypted files** under `roles/reverse-proxy/files/`.
   - The `reverse-proxy` role uses `ansible.builtin.copy` to place them on the server:
     ```yaml
     - name: Place TLS certificate fullchain
       ansible.builtin.copy:
         src: vault-fullchain.pem
         dest: /opt/qatu/certs/fullchain.pem
         owner: root
         group: qatu
         mode: '0640'

     - name: Place TLS certificate private key
       ansible.builtin.copy:
         src: vault-privkey.pem
         dest: /opt/qatu/certs/privkey.pem
         owner: root
         group: qatu
         mode: '0640'
     ```
   - Nginx `lb` mounts `/opt/qatu/certs` as a read-only volume (`:ro`).

6. **Idempotency proof points:**
   Every task uses idempotent Ansible modules that produce zero changes on subsequent runs with identical state:
   - Docker installation: `ansible.builtin.apt` (`state: present`).
   - Network creation: `community.docker.docker_network` (`name: qatu-edge`, `state: present`).
   - Directory hierarchy: `ansible.builtin.file` (`state: directory`, `owner: root`, `group: qatu`, `mode: '0750'`).
   - Configuration & `.env` rendering: `ansible.builtin.template` (`dest: /opt/qatu/.env`, `mode: '0600'`, `owner: root`, `group: qatu`, `no_log: true`).
   - TLS certificates: `ansible.builtin.copy` (`dest: /opt/qatu/certs/`, `mode: '0640'`, `owner: root`, `group: qatu`).
   - Container orchestration: `community.docker.docker_compose_v2` (`state: present`, `pull: policy_on_build` or `pull: always` with pinned tags, check-mode aware).
   - Guarantee: A second consecutive run of `ansible-playbook -i inventories/dev/hosts.yml playbooks/deploy.yml` reports `changed=0`.

7. **Execution model:**
   Three models were evaluated:
   - Workstation-driven manual execution: Run by operators from authenticated laptops using `~/.vault-pass-qatu` and SSH keys.
   - GitLab CI manual deployment job: Triggered via pipeline with masked variables.
   - On-server local execution: Running Ansible directly inside the target VM.
   - *Decision:* Recommend **workstation-driven execution** for the 1-week laboratory. It requires no additional CI runner SSH ingress or secret injection infrastructure, provides immediate visual feedback, and matches team access patterns. GitLab CI manual deployment is retained as a post-lab stretch goal. On-server local execution is rejected due to host bootstrapping circular dependencies.

8. **Service ordering and healthcheck gating:**
   Execution order enforces prerequisite dependencies across network tiers:
   `common` -> `docker` -> `sonarqube` -> `reverse-proxy` -> `qatu-rabbitmq` -> `qatu-api` -> `qatu-client`
   - Gate 1: Between `sonarqube` and `reverse-proxy`, `ansible.builtin.uri` polls `http://127.0.0.1:9000/sonar/api/system/status` until `status == "UP"`.
   - Gate 2: The `reverse-proxy` starts `lb` and verifies `https://127.0.0.1/healthz` returns HTTP 200.
   - Gate 3: `qatu-api` runs Compose, executing database migrations via `entrypoint.sh`, and polls the container health endpoint (`http://127.0.0.1:3000/healthz` or docker health status).
   - Gate 4: `qatu-client` launches only after `qatu-api` reports healthy, ensuring deferred DNS resolution in client nginx resolves upstream cleanly.

9. **Linting and static analysis standards:**
   To guarantee playbook quality, four automated checks must pass before any push to `devops/tracking`:
   - `ansible-lint --profile production playbooks/deploy.yml`
   - `yamllint .`
   - `ansible-playbook -i inventories/dev/hosts.yml playbooks/deploy.yml --syntax-check`
   - `ansible-inventory -i inventories/dev/hosts.yml --list`
   These commands are documented in `README.md` and configured as a Git pre-push hook.

10. **Rollback procedures:**
    Two operational failure scenarios and their concrete recovery runbooks:
    - *Scenario A — Bad configuration or template commit:*
      Revert local Git state to the last known-good commit and execute the deployment playbook:
      ```bash
      git checkout <prior-green-commit> -- playbooks roles inventories
      ansible-playbook -i inventories/dev/hosts.yml playbooks/deploy.yml
      ```
    - *Scenario B — Bad container image release:*
      Pin the image tag back to the previous stable release in `inventories/dev/group_vars/all.yml` and execute the specific role tag:
      ```bash
      # Revert image tag in group_vars/all.yml, then run:
      ansible-playbook -i inventories/dev/hosts.yml playbooks/deploy.yml --tags qatu-api
      # or for frontend:
      ansible-playbook -i inventories/dev/hosts.yml playbooks/deploy.yml --tags qatu-client
      ```

11. **Staging environment extension (future):**
    The directory `inventories/staging/` is created as an inventory skeleton (`hosts.yml`, `group_vars/all.yml`, `group_vars/all/vault.yml`). It mirrors `dev` variable names without active hosts. Staging is declared strictly out of scope until the university confirms secondary hostname DNS allocation and TLS certificates.

12. **SonarQube first-scan baseline risk:**
    SonarQube "Previous Version" leakage period requires a prior analysis baseline to evaluate New Code conditions. On the very first scan of `qatu-api` or `qatu-client`, SonarQube measures overall code metrics, but New Code conditions evaluate against the initial snapshot. The baseline reset semantics take effect starting from the second release tag.

## Recommendation
Adopt a **role-based modular Ansible structure (Option B)** combined with **Compose on target (Option D)**. Distribute secrets via Ansible Vault rendered to `/opt/qatu/.env` (`0600`), deliver TLS certificates via vault-encrypted files in `roles/reverse-proxy/files/` (`0640`), enforce workstation-driven execution, gate SonarQube on a verified "Qatu Way" gate check, enforce strict role healthcheck gating, and validate all changes with `ansible-lint --profile production` and `yamllint`.

This recommendation serves as the basis for [ADR-029: Ansible Deployment Strategy](../../Architecture/ADR/ADR-029-Ansible-Deployment-Strategy).

## Decision
**Accepted.** See ADR-029.

## Date
2026-11-24

## References
- [ADR-029: Ansible Deployment Strategy](../../Architecture/ADR/ADR-029-Ansible-Deployment-Strategy)
- [ADR-016: Containerization](../../Architecture/ADR/ADR-016-Containerization)
- [ADR-018: DevOps Topology](../../Architecture/ADR/ADR-018-DevOps-Topology)
- [ADR-020: Database Topology and Schema Ownership](../../Architecture/ADR/ADR-020-Database-Topology-and-Schema-Ownership)
- [ADR-025: Cloud Deployment with Ansible](../../Architecture/ADR/ADR-025-Cloud-Deployment-With-Ansible)
- [ADR-026: Environment Variable Management](../../Architecture/ADR/ADR-026-Environment-Variable-Management)
- [ADR-027: Deployment Architecture](../../Architecture/ADR/ADR-027-Deployment-Architecture)
- [ADR-028: Quality Gates and Release Versioning](../../Architecture/ADR/ADR-028-Quality-Gates-And-Release-Versioning)
- [SP-24: Cloud Deployment with Ansible](SP-24-Cloud-Deployment-With-Ansible)
- [SP-25: Environment Variable Management](SP-25-Environment-Variable-Management)
- [SP-26: Deployment Architecture](SP-26-Deployment-Architecture)
- [SP-27: Quality Gates and Release Versioning](SP-27-Quality-Gates-And-Release-Versioning)
