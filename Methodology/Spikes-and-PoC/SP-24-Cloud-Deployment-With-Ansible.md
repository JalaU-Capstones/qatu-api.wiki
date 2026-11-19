---
title: SP-24-Cloud-Deployment-With-Ansible
---
# Spike SP-24: Cloud Deployment with Ansible

## Objective
Define a repeatable, reversible approach to deploy Qatu's API and client containers to an authorized university-cloud VM or comparable Ubuntu cloud host using Ansible and the Sprint 7 release process.

## Timebox
- Date: 2026-11-18
- Scope: Deployment architecture and runbook design; cloud account provisioning and production deployment are separate tasks.

## Participants
- Gabriel Mamani (@Gadrlee)
- Alejandro Botina (@CodeWithBotinaOficial)
- Agustín Mounier (@agusmounier)

## Context
The stack is containerized with Compose and an nginx load balancer/TLS boundary (ADR-016 and ADR-018). DevOps Lab Week 4 includes Ansible + SonarQube/Postgres work (#7), backend and frontend CI changes (#8 and #9), and the team-wide `v2.0.0` release (#10). University cloud permissions, quotas, DNS, and production secrets must be confirmed before a deployment target can be promised.

## Options Considered

### Option 1 — Manual VM setup and deployment
- **Pros:** Lowest initial automation effort.
- **Cons:** Configuration drift, undocumented changes, and inconsistent recovery.

### Option 2 — Ansible playbooks for a provisioned Ubuntu VM
- **Pros:** Idempotent host configuration and repeatable deployment; reuses Lab Week 4 Ansible work.
- **Cons:** Requires inventory, SSH access, secret handling, and explicit cloud prerequisites.

### Option 3 — Managed container platform
- **Pros:** Provider-managed host operations and potential autoscaling.
- **Cons:** May not be available in the university account; can diverge from the Compose topology and lab requirements.

### Option 4 — Full cloud provisioning as code plus configuration management
- **Pros:** Reproducible infrastructure lifecycle.
- **Cons:** Adds provider-specific IaC and permissions beyond the current one-week scope.

## Investigation

### Findings
1. The existing Compose services, network boundaries, health checks, and nginx TLS policy provide a deployable application topology; cloud ingress and host configuration remain environment-specific.
2. Ansible can converge an already-provisioned supported Ubuntu VM using `apt`-based Docker Engine installation and idempotent tasks. A cloud VM itself should not be assumed available until access, quota, network, and DNS are confirmed.
3. Secrets must be injected through protected CI variables or an approved secret store/Ansible Vault; they must not be committed, logged, baked into images, or copied into public artifacts.
4. Deployment needs restricted SSH and ingress rules, a CA-valid TLS certificate for public production, health checks, persistent data/backup planning, and a defined failure/rollback path.
5. The `v2.0.0` images from issue #10 should be immutable deployment inputs. Rollback should redeploy the last known-good image/configuration, not delete or rewrite a published tag.
6. This spike is a design review; it does not claim that a university VM, DNS name, certificate, or cloud credentials have been provisioned.

## Recommendation
Use **Ansible to configure and deploy onto an authorized Ubuntu LTS VM**, keeping cloud-resource provisioning outside the initial playbook unless the university account explicitly grants the necessary API permissions. Reuse the Compose topology and pinned image references produced by the `v2.0.0` release. Playbooks must be idempotent, install Docker Engine through the supported `apt` repository (not snap), validate required variables, and configure only necessary firewall access (restricted SSH and public HTTP/HTTPS as approved). Inject secrets via protected CI variables or an approved vault; never commit them. Deploy behind the existing nginx boundary with a CA-issued TLS certificate for public production, run health checks and migrations in a controlled order, retain persistent data, and document backup and rollback to the previous immutable image tag. Treat cloud access, DNS, TLS, backups, and monitoring as deployment gates.

This recommendation is the basis for [ADR-025: Cloud Deployment with Ansible](../../Architecture/ADR/ADR-025-Cloud-Deployment-With-Ansible).

## Decision
**Accepted.** See ADR-025.

## Date
2026-11-18

## References
- [ADR-025: Cloud Deployment with Ansible](../../Architecture/ADR/ADR-025-Cloud-Deployment-With-Ansible)
- [ADR-016: Containerization](../../Architecture/ADR/ADR-016-Containerization)
- [ADR-018: DevOps Topology](../../Architecture/ADR/ADR-018-DevOps-Topology)
- [Architecture/DevOps](../../Architecture/DevOps)
- [Sprint 7](../../Sprints/Sprint-07)
- DevOps Lab Week 4 tracking: [#7](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/7), [#8](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/8), [#9](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/9), [#10](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/10)
