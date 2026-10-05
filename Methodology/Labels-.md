---
title: Labels
---
# Labels

## Status
Approved by the team on 2026-10-05.

## Purpose
Labels are used in GitLab to categorize, filter, and track issues, merge requests, and epics. They provide a consistent taxonomy across the group and its repositories. All labels are created at the **subgroup level** (`grupo-2`) so they are inherited by both the `api` and `client` repositories. This ensures consistency and avoids duplication.

## How to Create Labels at the Subgroup Level

1. Navigate to the subgroup: `https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2`
2. In the left sidebar, go to **Issues** > **Labels**.
3. Click **New label**.
4. Enter the **Title**, **Description**, and **Background color** exactly as specified in this document.
5. Click **Create label**.
6. Repeat for each label.

Labels created at the subgroup level are automatically available in all child projects (`api` and `client`). Do not create duplicate labels at the project level.

## Label Categories

| Category | Prefix | Purpose |
|----------|--------|---------|
| Type | `type::` | Classifies the nature of the work item |
| Priority | `priority::` | Indicates MoSCoW priority |
| Status | `status::` | Tracks the current state of the work item |
| Epic | `epic::` | Links the work item to a product epic |
| Repository | `repo::` | Indicates which repository the work item belongs to |
| Ceremony | `ceremony::` | Marks ceremony-related issues or notes |
| Component | `component::` | Indicates the technical component affected |
| Estimate | `estimate::` | Story point estimate |
| Special | (none) | Special-purpose labels for workflow |

---

## Type Labels

| Title | Description | Background Color |
|-------|-------------|------------------|
| `type::feature` | New feature or functionality that delivers value to the user. | `#28A745` |
| `type::bug` | Bug or defect in existing functionality. | `#DC3545` |
| `type::task` | Technical task or chore that does not directly deliver user value. | `#0D6EFD` |
| `type::spike` | Time-boxed investigation or research to reduce uncertainty. | `#6F42C1` |
| `type::documentation` | Documentation, Wiki pages, or comments. | `#17A2B8` |
| `type::chore` | Maintenance work such as dependency updates or configuration. | `#6C757D` |

## Priority Labels (MoSCoW)

| Title | Description | Background Color |
|-------|-------------|------------------|
| `priority::must` | Must have. Critical for the project to function. Without these, the product is not viable. | `#B60205` |
| `priority::should` | Should have. Important but not critical. Workarounds may exist. | `#D93F0B` |
| `priority::could` | Could have. Nice to have. Included if time and resources permit. | `#FBCA04` |
| `priority::wont` | Won't have. Explicitly out of scope for this project. | `#6C757D` |

## Status Labels

| Title | Description | Background Color |
|-------|-------------|------------------|
| `status::todo` | Not started. Item is in the backlog and ready to be picked up. | `#E4E669` |
| `status::in-progress` | Currently being worked on. | `#1D76DB` |
| `status::review` | In code review or awaiting feedback. | `#5319E7` |
| `status::done` | Completed and meets the Definition of Done. | `#0E8A16` |
| `status::blocked` | Cannot proceed due to a dependency, blocker, or impediment. | `#B60205` |

## Epic Labels

| Title | Description | Background Color |
|-------|-------------|------------------|
| `epic::authentication` | Related to EP-01: Authentication and User Management. | `#1D76DB` |
| `epic::catalog` | Related to EP-02: Product Catalog and Search. | `#0E8A16` |
| `epic::cart` | Related to EP-03: Shopping Cart and Checkout. | `#FBCA04` |
| `epic::orders` | Related to EP-04: Order Management. | `#D93F0B` |
| `epic::seller` | Related to EP-05: Seller Management. | `#5319E7` |
| `epic::admin` | Related to EP-06: Administration and Reporting. | `#B60205` |
| `epic::ratings` | Related to EP-07: Ratings and Communication. | `#C2E0C6` |
| `epic::notifications` | Related to EP-08: Notifications. | `#BFD4F2` |
| `epic::security` | Related to EP-09: Security and Compliance. | `#000000` |
| `epic::performance` | Related to EP-10: Performance and Availability. | `#E99695` |
| `epic::frontend` | Related to EP-11: Responsive Frontend. | `#F9D0C4` |
| `epic::devops` | Related to EP-12: Infrastructure and DevOps. | `#006B75` |
| `epic::documentation` | Related to EP-13: Documentation and API Contract. | `#0075CA` |
| `epic::testing` | Related to EP-14: Testing and Quality. | `#D4C5F9` |

## Repository Labels

| Title | Description | Background Color |
|-------|-------------|------------------|
| `repo::api` | Issue belongs to the API repository. | `#1D76DB` |
| `repo::client` | Issue belongs to the client repository. | `#FBCA04` |
| `repo::wiki` | Issue belongs to the Wiki or documentation. | `#0075CA` |

## Ceremony Labels

| Title | Description | Background Color |
|-------|-------------|------------------|
| `ceremony::planning` | Related to Sprint Planning. | `#5319E7` |
| `ceremony::daily` | Related to Daily Scrum. | `#1D76DB` |
| `ceremony::review` | Related to Sprint Review. | `#0E8A16` |
| `ceremony::retrospective` | Related to Sprint Retrospective. | `#D93F0B` |

## Component Labels

| Title | Description | Background Color |
|-------|-------------|------------------|
| `component::backend` | Affects the backend API. | `#006B75` |
| `component::frontend` | Affects the frontend SPA. | `#F9D0C4` |
| `component::database` | Affects the PostgreSQL database or migrations. | `#BFD4F2` |
| `component::infrastructure` | Affects CI/CD, deployment, or infrastructure. | `#C2E0C6` |

## Estimate Labels

| Title | Description | Background Color |
|-------|-------------|------------------|
| `estimate::1` | Trivial. Very simple change, no unknowns. | `#C2E0C6` |
| `estimate::2` | Simple. Straightforward task, minimal complexity. | `#BFD4F2` |
| `estimate::3` | Moderate. Some complexity, well understood. | `#FBCA04` |
| `estimate::5` | Complex. Significant work, some unknowns. | `#F9D0C4` |
| `estimate::8` | Very complex. Large task, multiple components. | `#D93F0B` |
| `estimate::13` | Epic-sized. Too large, must be split. | `#B60205` |

## Special Labels

| Title | Description | Background Color |
|-------|-------------|------------------|
| `good-first-issue` | Suitable for a new contributor or a team member new to the area. | `#7057FF` |
| `help-wanted` | Extra attention or assistance is needed. | `#008672` |
| `needs-review` | Awaiting code review or feedback. | `#5319E7` |
| `wontfix` | This will not be worked on. | `#FFFFFF` |
| `duplicate` | This issue or merge request already exists. | `#CFD3D7` |
| `blocked` | Cannot proceed due to a dependency or impediment. | `#B60205` |
| `technical-debt` | Refactoring or improvement of existing code. | `#6C757D` |
| `security` | Related to security vulnerabilities or hardening. | `#000000` |

## Label Usage Guidelines

### On Issues

- Every issue must have at least one `type::` label and one `priority::` label.
- Every issue must have exactly one `status::` label. It starts as `status::todo` and is updated as work progresses.
- Every issue must have one `epic::` label linking it to its parent epic.
- Every issue must have one `repo::` label indicating which repository it belongs to.
- Every issue should have one `estimate::` label once estimated.
- Add `component::` labels if the issue spans multiple components or if it is useful for filtering.

### On Merge Requests

- Every merge request must reference at least one issue (e.g., "Closes #12").
- Every merge request must have a `type::` label matching the primary type of work.
- Every merge request must have a `repo::` label.
- Add `needs-review` when the merge request is ready for review. Remove it when approved.

### On Epics

- Every epic must have its corresponding `epic::` label.
- Every epic must have a `priority::` label.
- Epics do not have a `status::` label; their progress is tracked through linked issues.

### On Spikes

- Spikes must have `type::spike` and the relevant `epic::` label.
- Spikes must have an `estimate::` label.
- Spikes are closed when the findings are documented in the Wiki and the ADR is updated.

## Label Maintenance

- Labels are created at the subgroup level only.
- Do not create labels at the project level to avoid duplication.
- If a new label is needed, it must be approved by the Tech Lead and documented in this page before creation.
- If a label is no longer used, it is removed from the subgroup and this page is updated.
- The Tech Lead is responsible for maintaining this document and the GitLab label configuration.

## GitLab Label Color Reference

GitLab accepts hex colors without the `#` prefix in the API and UI. In this document, colors are shown with `#` for readability. When creating labels in GitLab, enter the value without `#` (e.g., `28A745` instead of `#28A745`).

## References
- Artifacts/Product-Backlog
- Artifacts/Epics
- Methodology/Scrum-and-Scrumban
- GitLab Labels documentation: https://docs.gitlab.com/ee/user/project/labels.html