---
title: SP-27-Quality-Gates-And-Release-Versioning
---
# Spike SP-27: Quality Gates and Release Versioning

## Objective
Define the SonarQube Quality Gate conditions for `qatu-api` and `qatu-client`, the coverage-reporting tooling, the CI scanner execution pipeline, and the release versioning strategy for the upcoming delivery cycle.

## Timebox
- Date: 2026-11-24
- Scope: SonarQube 10.x Quality Gate design, code coverage integration for backend and frontend, scanner CI job specification, and SemVer 2.0.0 release version alignment.

## Participants
- Gabriel Mamani (@Gadrlee)
- Alejandro Botina (@CodeWithBotinaOficial)
- Agustín Mounier (@agusmounier)

## Context
Qatu Marketplace uses a single shared SonarQube Community LTS 10.x instance hosted on the cloud server and reverse-proxied at `https://codigorotosa.devops.jala.edu/sonar/` (ADR-027). The instance serves two projects: `qatu-api` and `qatu-client`. Existing test coverage thresholds require 80% lines, 80% functions, 80% statements, and 70% branches. The upcoming delivery cycle must publish production container images adhering to the SemVer policy documented in `Architecture/DevOps.md`.

## Options Considered

### Quality Gate Options

#### Option 1 — Default "Sonar way" gate (built-in, uncustomized)
- **Pros:** Zero configuration; ships natively with SonarQube.
- **Cons:** Only checks new code coverage (80%) and ignores overall code coverage; lacks explicit enforcement for Qatu's overall 80% line threshold and duplication limits.

#### Option 2 — Single custom "Qatu Way" gate shared by both projects (Recommended)
- **Pros:** Enforces identical quality standards across backend and frontend; mandates 80% coverage on both overall and new code; enforces A-grade ratings and 100% security hotspot review; low maintenance overhead for a 3-person team.
- **Cons:** Strictly fails pipeline builds if either repository falls below 80% overall line coverage.

#### Option 3 — Two separate gates (one per project)
- **Pros:** Enables independent gate thresholds for backend and frontend.
- **Cons:** Duplicates configuration maintenance; introduces inconsistent quality definitions when both codebases target identical engineering standards.

#### Option 4 — Shared gate with language-specific metric overrides
- **Pros:** Provides granular language-specific condition overrides.
- **Cons:** Unnecessary configuration overhead for two JavaScript/TypeScript codebases.

### Release Versioning Options

#### Option A — Asymmetric bump: Backend v2.1.0 + Frontend v2.0.0 (Recommended)
- **Pros:** Conforms strictly to SemVer 2.0.0. The backend (currently at `2.0.0`) adds backward-compatible quality scanning and CI features, warranting a MINOR bump to `v2.1.0`. The frontend (currently at `0.1.0`) achieves its first production release, warranting a MAJOR bump permitted by SemVer 2.0.0 §4 (`0.y.z` to `X.0.0`). Synchronizes both repositories under the `v2.x` major family.
- **Cons:** Releases have different minor components (`2.1.0` vs `2.0.0`).

#### Option B — Symmetric bump: Both repositories to v2.1.0
- **Pros:** Produces identical release strings for both repositories.
- **Cons:** Violates SemVer semantics for the frontend by skipping `2.0.0` from `0.1.0`, falsely implying a minor feature update on top of a non-existent `2.0.0` release.

#### Option C — Independent release: Backend v2.1.0 + Frontend v1.0.0
- **Pros:** Standard `v1.0.0` milestone for a first production release.
- **Cons:** Violates the team policy in `DevOps.md` requiring both repositories to maintain aligned MAJOR versions (`v2.x`) following the v2.0.0 infrastructure baseline.

## Investigation

### Findings
1. **SonarQube 10.x Quality Gate conditions and new-code baseline:**
   SonarQube evaluates conditions across two scopes: "New Code" (changes within a leakage period) and "Overall Code". The team adopts "Previous Version" as the New Code baseline setting. Each tagged release resets the baseline, ensuring that every merge request is evaluated strictly against the previous release tag.
   The recommended "Qatu Way" gate conditions:

   | Metric | Scope | Threshold | Operator |
   |---|---|---|---|
   | Line Coverage | New Code | 80.0% | Is less than |
   | Line Coverage | Overall Code | 80.0% | Is less than |
   | Maintainability Rating | Overall Code | A | Is worse than |
   | Reliability Rating | Overall Code | A | Is worse than |
   | Security Rating | Overall Code | A | Is worse than |
   | Security Hotspots Reviewed | Overall Code | 100% | Is less than |
   | Duplicated Lines | New Code | 3.0% | Is greater than |

   *Note on branch coverage:* SonarQube's built-in coverage metric calculates line coverage. The team's 70% branch threshold cannot be defined as a standalone SonarQube gate condition and MUST continue to be enforced directly by the test runners in CI.

2. **Backend coverage status:**
   Inspection of `qatu-api/.gitlab-ci.yml` and `vitest.config.js` confirms that `pnpm test:coverage` already uses `@vitest/coverage-v8` with reporters `['text', 'json', 'html', 'cobertura']`. It generates a valid Cobertura XML file at `coverage/cobertura-coverage.xml` and enforces thresholds: lines 80%, functions 80%, statements 80%, branches 70%.

3. **Frontend coverage status and tooling decision:**
   Inspection of `qatu-client/package.json` confirms that the frontend currently runs `jasmine-browser-runner runSpecs` with Puppeteer, but lacks a `test:coverage` script and has no coverage tool installed.
   - *Evaluation:* `nyc` (with `vite-plugin-istanbul`) vs. `c8` (wrapping Puppeteer V8 coverage). `nyc` with `vite-plugin-istanbul` is mature for browser-executed Jasmine specs, generating standard LCOV reports.
   - *Recommendation:* Implement `pnpm test:coverage` in `qatu-client` using `nyc` or `c8` to output `coverage/lcov.info` while enforcing the 80/80/80/70 threshold locally.

4. **Scanner invocation and property mapping:**
   GitLab CI will execute analysis via the official container image `sonarsource/sonar-scanner-cli:11`.
   Properties configuration:
   - Shared flags:
     `-Dsonar.host.url=$SONAR_HOST_URL`
     `-Dsonar.token=$SONAR_TOKEN`
     `-Dsonar.sources=src`
   - Backend (`qatu-api`):
     `-Dsonar.projectKey=qatu-api`
     `-Dsonar.coverageReportPaths=coverage/cobertura-coverage.xml`
   - Frontend (`qatu-client`):
     `-Dsonar.projectKey=qatu-client`
     `-Dsonar.javascript.lcov.reportPaths=coverage/lcov.info`

5. **CI pipeline integration:**
   - Backend: Positioned after `coverage` stage and before `build-image`.
   - Frontend: Positioned after `test`/`coverage` stage and before `build` and `publish:image`.
   - Structure: Split into two distinct jobs:
     1. `sonarqube-check`: Uploads source files and coverage reports to SonarQube.
     2. `sonarqube-quality-gate`: Runs with `-Dsonar.qualitygate.wait=true` to poll the server and enforce gate status, providing distinct status reporting in the GitLab CI UI.

6. **SemVer mapping and release validation:**
   - `qatu-api`: `2.0.0` -> `2.1.0` (MINOR feature addition of SonarQube integration without breaking changes).
   - `qatu-client`: `0.1.0` -> `2.0.0` (MAJOR initial production release per SemVer §4, synchronizing with backend line).
   - Authoritative policy resides in `Architecture/DevOps.md` ("Semantic Versioning & Release Process").

7. **Container image tag set requirements:**
   Per `DevOps.md`, every release must publish 3 tags:
   - Backend: `DEV-2.1.0`, `v2.1.0`, `latest`.
   - Frontend: `DEV-2.0.0`, `v2.0.0`, `latest`.
   - *Defect identified:* `qatu-client/.gitlab-ci.yml` currently publishes only `$CI_COMMIT_TAG` and `latest`. Adding the `DEV-X.Y.Z` tag is a mandatory remediation tracked in the frontend CI ticket.

8. **Rejected release alternatives:**
   - Both repos `v2.1.0`: Rejected because frontend has never had a 2.0.0 release.
   - Frontend `v1.0.0`: Rejected because it breaks cross-repo major version parity established in `DevOps.md`.

9. **Open questions and risks:**
   - Running the SonarQube scanner on the frontend before `test:coverage` generates `coverage/lcov.info` will trigger a gate failure. Ticket sequencing must land frontend coverage tooling before enforcing quality gate failure.
   - The first analysis on a new SonarQube instance will lack historical baseline data; New Code tracking activates upon initial tag creation.

10. **Pre-release gate enforcement:**
    Tag pipelines must execute the SonarQube scanner and gate checks. If the Quality Gate is red, the pipeline will terminate before container publication. Tags must only be pushed from verified green release branches.

## Recommendation
Adopt **Option 2 (Single custom "Qatu Way" gate shared across both projects)** with "Previous Version" as the New Code baseline. Adopt **Option A (Backend `v2.1.0` and Frontend `v2.0.0`)** for release versioning. Require `qatu-client` to add `pnpm test:coverage` producing `coverage/lcov.info`, use `sonarsource/sonar-scanner-cli:11` in two-job pipeline stages, and update frontend CI to publish `DEV-2.0.0`.

This recommendation forms the basis for [ADR-028: Quality Gates and Release Versioning](../../Architecture/ADR/ADR-028-Quality-Gates-And-Release-Versioning).

## Decision
**Accepted.** See ADR-028.

## Date
2026-11-24

## References
- [ADR-028: Quality Gates and Release Versioning](../../Architecture/ADR/ADR-028-Quality-Gates-And-Release-Versioning)
- [ADR-016: Containerization](../../Architecture/ADR/ADR-016-Containerization)
- [ADR-018: DevOps Topology](../../Architecture/ADR/ADR-018-DevOps-Topology)
- [ADR-026: Environment Variable Management](../../Architecture/ADR/ADR-026-Environment-Variable-Management)
- [ADR-027: Deployment Architecture](../../Architecture/ADR/ADR-027-Deployment-Architecture)
- [SP-25: Environment Variable Management](SP-25-Environment-Variable-Management)
- [SP-26: Deployment Architecture](SP-26-Deployment-Architecture)
- [DevOps Architecture](../../Architecture/DevOps)
