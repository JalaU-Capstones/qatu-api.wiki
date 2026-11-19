---
title: ADR-025-Cloud-Deployment-With-Ansible
---
# ADR-025: Cloud Deployment with Ansible

## Status
Accepted

## Date
2026-11-18

## Context
Qatu's API and client are containerized and use a Compose topology with an nginx TLS boundary (ADR-016 and ADR-018). Sprint 7 DevOps Lab Week 4 adds Ansible and CI work, followed by the team-wide `v2.0.0` release. A university-cloud VM may be constrained by account access, quotas, DNS, and certificate availability; those are deployment prerequisites, not assumptions.

## Decision
Use **Ansible to idempotently configure and deploy Qatu to an authorized Ubuntu LTS VM**. Keep cloud-resource provisioning outside the initial playbooks unless the university account explicitly grants the required cloud API permissions.

- Install Docker Engine through the supported `apt` repository, not snap. Validate supported OS, inventory, and required variables before making changes.
- Deploy the existing Compose topology using immutable, pinned release image tags. Do not rebuild or retag an image on the target host.
- Inject secrets through protected CI variables or an approved secret store/Ansible Vault. Never commit secrets, log them, or bake them into images.
- Restrict SSH to approved sources and expose only approved public HTTP/HTTPS ingress. Use a CA-issued certificate for public production; dev/staging self-signed TLS remains per ADR-018.
- Run health checks and database migrations in a controlled order. Preserve persistent data and document backup/restore expectations.
- Roll back by redeploying the prior known-good immutable image and configuration, not by deleting or rewriting a published release tag.
- Treat cloud access, DNS, TLS, backups, and monitoring as deployment gates. This ADR does not claim a VM or production environment is already provisioned.

The decision is based on [SP-24: Cloud Deployment with Ansible](../../Methodology/Spikes-and-PoC/SP-24-Cloud-Deployment-With-Ansible) and aligns with tracking issues [#7](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/7), [#8](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/8), [#9](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/9), and [#10](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/10).

## Consequences

### Positive
- Host configuration and deployment are repeatable and reviewable.
- The deployment reuses existing Compose, container, and network decisions.
- Immutable images and a documented rollback path reduce release ambiguity.
- Cloud account constraints are explicit go/no-go gates.

### Negative
- Ansible inventory, SSH access, secrets, and environment-specific variables must be maintained.
- A single VM remains a limited-capacity deployment and is not a high-availability design.
- Public production depends on DNS, a trusted TLS certificate, backups, and operational monitoring.
- Cloud-resource creation may remain a manual university-portal step until API permissions are confirmed.

## Alternatives Considered
- **Manual VM setup:** rejected due to drift and poor repeatability.
- **Managed container platform:** deferred because availability and fit with the lab's Compose topology are unconfirmed.
- **Full provider-specific infrastructure-as-code:** deferred because it adds permissions and tooling outside the current sprint scope.

## References
- [SP-24: Cloud Deployment with Ansible](../../Methodology/Spikes-and-PoC/SP-24-Cloud-Deployment-With-Ansible)
- [ADR-016: Containerization](ADR-016-Containerization)
- [ADR-018: DevOps Topology](ADR-018-DevOps-Topology)
- [Architecture/DevOps](../DevOps)
- [Sprint 7](../../Sprints/Sprint-07)
- DevOps Lab Week 4 issues: [#7](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/7), [#8](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/8), [#9](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/9), [#10](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/work_items/10)
