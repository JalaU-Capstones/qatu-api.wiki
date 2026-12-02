---
title: ADR-032-Dual-CI-Architecture
---
# ADR-032: Dual-CI Architecture (GitHub Actions + GitLab CI)

## Status
Accepted

## Date
2026-12-02

## Context
Qatu Marketplace engineering spans three repositories — `tracking` (Ansible), `qatu-api`, and `qatu-client` — mirrored on GitLab (primary, issues, wiki, and CI) and GitHub (code mirror and Actions CI). Historical constraints on GitLab CI compute led to GitLab-only issue tracking and GitHub Actions as the CI of record for several sprints.

GitLab CI compute is available again, and delivery is moving from dev-only toward production with an LTS-tagging pipeline. A single CI of record does not provide independent validation across both providers. SP-31 identifies CI parity, CI secret parity, CI-executable rollback, and environment-specific Sonar behavior as gaps G-01, G-13, G-14, and G-15.

The app repositories contain GitHub Actions and GitLab CI configuration, including `publish-image.yml` workflows. The tracking repository currently has a GitHub Actions workflow but no `.gitlab-ci.yml`; full three-repository parity therefore requires follow-up implementation.

GHCR is public and is the deployment registry. The GitLab Container Registry remains private and must stay version- and digest-synchronized with GHCR. Dev and production use separate Ansible Vault passwords named `ANSIBLE_VAULT_PASSWORD_DEV` and `ANSIBLE_VAULT_PASSWORD_PROD`. ADR-034, covering production deployment, production Supabase setup, and database seeds, is in scope for Dec 6.

## Decision
Qatu Marketplace adopts **dual-CI with enforced parity**:

1. **Both CI platforms are first-class.** Every CI workflow in a repository must have a functionally equivalent counterpart on the other platform. A repository-specific job may be omitted only when that workflow is not applicable to that repository, with the reason documented.

2. **Parity contract.** Equivalent workflows must use:
   - The same job names within each repository (case-sensitive `snake_case`, such as `lint`, `build`, `test`, `coverage`, `sonar`, `publish`, `deploy`, and `rollback`).
   - The same command invocations and inputs, including the applicable lint, test, coverage, build, acceptance, and publish commands. A CI platform must not silently omit a required command.
   - The same secret names. Values are configured independently in each platform and are not synchronized. Names must match so the workflow contract remains portable.
   - The same failure criteria and acceptance conditions. The same input must not pass on one platform and fail on the other without a documented platform-specific defect.
   - Equivalent artifact contents and logical names wherever artifacts are produced, such as `coverage-lcov`, `openapi-bundle`, and `dist`.

3. **Repository coverage.** `tracking`, `qatu-api`, and `qatu-client` must each have equivalent workflows on both platforms, beginning with the ticket that implements this ADR. The missing GitLab workflow in `tracking` remains an implementation gap until that ticket is complete.

4. **Trigger parity.** Both systems must implement equivalent Gitflow triggers:
   - CI validation on GitHub pull requests and GitLab merge requests targeting `develop`.
   - CD on push or merge to `main`.
   - Image publishing when a `vX.Y.Z` release tag is pushed.
   - Matching manual triggers through GitHub `workflow_dispatch` and GitLab `web` where manual operation is supported.
   - The tracking repository uses `main` as its primary branch and does not have a `develop` branch.

5. **Pipeline verification and retag outage exception.** Code is verified only when both platforms report success for the same source commit SHA. A missing, pending, or failed result on either platform blocks merging and normal release promotion. If a provider outage occurs after both CIs have passed for that source SHA, the mechanical DEV-to-LTS retag may run on the available CI platform. The operator must record the outage status page and timestamp in the ticket. This exception applies only to retagging; it does not bypass code validation or a failed pipeline.

6. **Single source of workflow truth.** CI configuration changes must be reviewed together in the same change request. The applicable GitHub Actions and GitLab CI files must be updated together; a one-platform-only change is incomplete unless it is an explicitly documented platform-specific exception.

7. **Sonar analysis parity and environment gate.** For development analysis, both platforms use the same Sonar project key, sources, scanner settings, and coverage report produced by the same test command. A production workflow must not scan against the development SonarQube instance. ADR-034, in scope for Dec 6, defines the production deployment and environment-specific gate behavior.

8. **Registry visibility and synchronization.** Development and production deployment images in GHCR are public. The GitLab Container Registry is private. Both registries must carry matching release tags and image digests, including DEV, SemVer, `latest`, and LTS tags. Anonymous GHCR pulls do not require credentials, but publishing requires write authorization to each registry. The equivalent workflows use the same credential names on both CI platforms, with independently configured, least-privilege values.

9. **Environment-specific CI secrets.** The same secret names must be configured independently in GitHub Actions secrets and GitLab CI/CD variables, with masking and protection enabled where supported. Use distinct environment credentials for Vault operations: `ANSIBLE_VAULT_PASSWORD_DEV` and `ANSIBLE_VAULT_PASSWORD_PROD`. The production Vault operator password is separate from the dev password; neither value belongs in the wiki or repository.

10. **Rollback job parity.** If a CI platform exposes a deployment rollback workflow, the other platform must expose an equivalent protected manual workflow with the same inputs and checks. The production rollback target is the previous LTS release, not a DEV tag; ADR-033 and ADR-034 define the delivery and production rollback procedures.

11. **Gitflow and Trigger Alignment.** CI validation runs on `pull_request` / `merge_request` targeting `develop`. CD (publish and acceptance) runs on push or merge to `main`, and on release tag pushes (`v*`). The `tracking` repository uses `main` as its primary branch (no `develop`).

## Consequences

### Positive
- Each repository receives independent validation from both CI providers, and a one-platform-only green result cannot authorize release promotion.
- Equivalent commands, secrets, and acceptance criteria make CI drift reviewable.
- Public GHCR images allow unauthenticated deployment pulls; the private GitLab registry provides a synchronized secondary copy.
- Environment-specific Sonar and Vault rules reduce the risk of production workflows using development services or secrets.

### Negative
- Every CI change requires coordinated updates and validation in two systems, increasing maintenance and contributor effort.
- Secrets are independently stored and rotated on both providers; their values can drift even when their names match.
- A provider outage blocks normal verification. The narrow retag exception is allowed only after both providers previously passed for the same source SHA and requires an auditable ticket record.
- Both providers consume CI compute on each applicable event; availability of sufficient GitLab minutes remains an operational dependency.
- Equivalent Sonar jobs can submit analyses for the same project from both providers; implementation must avoid treating provider-specific timing as different quality criteria.
- Keeping the private GitLab registry synchronized with public GHCR requires authenticated write access and digest checks in the publishing workflows.

## Alternatives Considered

**A — GitHub Actions only, with GitLab for issues and wiki.**  
Rejected because it leaves a single-provider CI validation path and does not satisfy the dual-CI requirement.

**B — GitLab CI only, with GitHub as a code mirror.**  
Rejected because it also leaves a single-provider validation path and would require replacing the existing GitHub Actions image-publishing workflows.

**C — Hybrid per-repository CI ownership.**  
Rejected because repositories would not have equivalent validation, secret names, and release criteria across providers.

**D — Third-party CI orchestrator on a dedicated VM.**  
Rejected because it adds operational infrastructure and maintenance without removing the requirement to validate on both GitHub Actions and GitLab CI.

## References
- [SP-31: Production Readiness Gap Analysis](../../Methodology/Spikes-and-PoC/SP-31-Production-Readiness-Gap-Analysis) — gaps G-01, G-13, G-14, and G-15.
- [ADR-025: Cloud Deployment with Ansible](ADR-025-Cloud-Deployment-With-Ansible)
- [ADR-026: Environment Variable Management](ADR-026-Environment-Variable-Management)
- [ADR-028: Quality Gates and Release Versioning](ADR-028-Quality-Gates-And-Release-Versioning)
- [ADR-033: CD Pipeline and LTS Tagging](ADR-033-CD-Pipeline-And-LTS-Tagging)
- ADR-034: Production Deployment, Supabase Production Setup, and Database Seeds (Dec 6 scope).
