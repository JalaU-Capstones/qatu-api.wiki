---
title: ADR-033-CD-Pipeline-And-LTS-Tagging
---
# ADR-033: CD Pipeline & LTS Tagging

## Status
Proposed

## Date
2026-12-02

## Context
DevOps Lab Week 6 requires an automated Continuous Delivery pipeline that tests the deployed application, promotes images through Semantic Versioning, and prepares them for production. Existing GitHub Actions workflows publish images, but acceptance testing and DEV-to-LTS promotion are not yet a unified, dual-CI release contract. ADR-032 requires both CI platforms to validate the same source SHA and defines the narrowly scoped outage exception for the mechanical retag step.

GHCR is public and used for deployment. The GitLab Container Registry is private and must stay synchronized with GHCR by release tag and image digest. Production deployment, the separate production Supabase setup, and specific database seeds are addressed by ADR-034, which is in scope for Dec 6.

## Decision

1. **Gitflow Triggers:**
   - **CI (Validate):** GitHub Actions runs on pull requests targeting `develop`; GitLab CI runs on merge requests targeting `develop`. Both run the repository's equivalent lint, test, build, and development Sonar checks as defined by ADR-032.
   - **CD (Publish):** A push or merge to `main` runs the main-branch build and publishes the `latest` image, then starts the deployment pipeline for the development environment. The `tracking` repository uses `main` as its primary branch and has no `develop`.
   - **Release Tagging:** A `release/vX.Y.Z` change updates the package version and `CHANGELOG.md`; pushing the matching `vX.Y.Z` tag triggers image publication. The release tag must match the package version. The built image receives `DEV-X.Y.Z`, `vX.Y.Z`, and `latest` tags.
   - Release publication must run on both CI platforms. The resulting GHCR and GitLab registry copies must have matching tags and manifest digests.

2. **Acceptance Testing:**
   After the development environment is updated with `DEV-X.Y.Z`, a CD job runs automatically on both CI platforms. It checks at least six API endpoints using `curl`, retries, and timeouts to allow for container startup. The endpoint list and expected status for each request must be maintained with the API contract.

   The endpoint list, expected status codes, and retry behavior are defined in [SP-33: Acceptance Testing Strategy](../../Methodology/Spikes-and-PoC/SP-33-Acceptance-Testing-Strategy). The health endpoint is `GET /health` and returns HTTP 200; an empty login request returns HTTP 400. The checks pass only when every endpoint returns its expected status.

3. **LTS Promotion:**
   Only after acceptance checks pass may the exact tested image digest be retagged from `DEV-X.Y.Z` to `LTS-X.Y.Z`. Publish that LTS tag to public GHCR and the private GitLab Container Registry, keeping their manifest digests synchronized. LTS tags represent production-ready artifacts and must not be overwritten with a different digest; the publishing job must fail if an existing LTS tag points to another digest.

4. **Provider Outage Exception (Option C):**
   ADR-032 requires both CI platforms to pass for the source SHA. If one provider is unavailable when the mechanical DEV-to-LTS retag is due, the retag may run on the available CI only if both providers already reported success for that exact source SHA. The operator records the unavailable provider's status page and timestamp in the ticket. This exception applies only to retagging; it does not permit merging code with a missing or failed CI result, nor does it bypass acceptance testing.

5. **Artifacts and Registry Credentials:**
   - Where applicable, CI retains `coverage/lcov.info` and `dist/` as artifacts for the relevant workflow.
   - Image tags and release versions follow SemVer; image tags include `DEV-X.Y.Z`, `vX.Y.Z`, `latest`, and `LTS-X.Y.Z` at their corresponding release stages.
   - GHCR images are public for deployment. Publishing requires write credentials even though pulls are public.
   - The GitLab Container Registry is private. Both CI platforms must have the least-privilege credentials needed to publish or synchronize the same image digest and tags to both registries. Secret names must follow ADR-032 and values must be stored independently in each platform.

6. **Production Handoff:**
   Ansible deploys the approved LTS image from GHCR to production using the separate production inventory and secrets defined by ADR-034. Production deployment and seed execution must not consume a DEV tag. Rollback selects the previous LTS digest/tag, not a DEV image.

## Consequences

### Positive
- Establishes a traceable path from a release tag through development acceptance to an LTS artifact.
- The same tested image digest is promoted and synchronized across GHCR and the GitLab Container Registry.
- Both CI platforms validate and perform the release flow, with the retag exception constrained to a documented provider outage.
- LTS tags become explicit production inputs for the Ansible deployment process.

### Negative
- The pipeline takes longer because it waits for development deployment and endpoint checks before LTS promotion.
- Publishing requires write credentials for both registries on both CI platforms; public GHCR visibility does not remove write authentication.
- A mismatch between registries, failed acceptance endpoint, or different digest blocks LTS promotion.
- Tag immutability must be enforced by registry permissions and digest checks in CI.

## Alternatives Considered

**A — Manually publish and promote images.**  
Rejected because it weakens the audit trail and makes it harder to prove that the production image is the one accepted in development.

**B — Build a separate production image.**  
Rejected because a production rebuild could differ from the image tested in development; the accepted artifact should be promoted by digest.

**C — Publish only to GHCR.**  
Rejected because the GitLab Container Registry is required to remain private and synchronized with GHCR.

## References
- [ADR-032: Dual-CI Architecture](ADR-032-Dual-CI-Architecture)
- [ADR-034: Production Deployment, Supabase Production Setup, and Database Seeds](ADR-034-Production-Deployment) — in-scope follow-up.
- [ADR-016: Containerization](ADR-016-Containerization)
- [ADR-028: Quality Gates and Release Versioning](ADR-028-Quality-Gates-And-Release-Versioning)
- [SP-31: Production Readiness Gap Analysis](../../Methodology/Spikes-and-PoC/SP-31-Production-Readiness-Gap-Analysis)
