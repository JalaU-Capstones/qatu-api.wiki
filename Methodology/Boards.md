---
title: Boards
---
# Boards

## Status
Approved by the team on 2026-10-05.

## Purpose
This document defines the configuration of the GitLab boards used by the Qatu Marketplace team. Two types of boards are used:

- **Epic Board:** For tracking progress of Epics at the subgroup level.
- **Issue Board:** For tracking the flow of Issues (User Stories, Tasks, Bugs, Spikes) in Kanban style.

Both boards are created at the **subgroup level** (`grupo-2`) so they aggregate work across the `api` and `client` repositories. Board configurations are documented here so any team member can recreate them if needed.

## How to Create Boards in GitLab

### Epic Board
1. Navigate to the subgroup: `https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2`
2. In the left sidebar, go to **Epics** > **Boards** > **New board**.
3. Enter the board name.
4. Configure the scopes as specified below.
5. Add additional filters if needed.
6. Click **Create board**.

### Issue Board
1. Navigate to the subgroup: `https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2`
2. In the left sidebar, go to **Issues** > **Boards** > **New board**.
3. Enter the board name.
4. Configure the scopes as specified below.
5. Remove the default Open/Closed scopes.
6. Add additional filters if needed.
7. Click **Create board**.

---

# Epic Boards

## Board 1: Qatu - Epic Roadmap

### Configuration

| Field | Value |
|-------|-------|
| Name | `Qatu - Epic Roadmap` |
| Scope type | Milestone |
| Scopes | `Midterm Release`, `Final Release` |
| Filters | Labels: `priority::must`, `priority::should` |

### Scope Details

| Scope | Description | Milestone |
|-------|-------------|-----------|
| Midterm Release | Epics expected to be completed by the Midterm Release (end of Sprint 4). | `Midterm Release` |
| Final Release | Epics expected to be completed by the Final Release (end of Sprint 7). | `Final Release` |

### Rationale

This board provides a roadmap view of which Epics are targeted for the Midterm Release and which are targeted for the Final Release. It helps the team and the Product Owner visualize the scope of each delivery milestone.

The filter excludes `priority::could` and `priority::wont` Epics because they are not committed for delivery. Only `Must` and `Should` Epics appear on the board.

### Usage Guidelines

- During Sprint Planning and Sprint Reviews, the team reviews this board to confirm alignment with the release milestones.
- If an Epic's target milestone changes, update the Epic's milestone field. The board updates automatically.
- If an Epic is added or removed from scope, update the labels and milestone accordingly.

---

## Board 2: Qatu - Epic Health

### Configuration

| Field | Value |
|-------|-------|
| Name | `Qatu - Epic Health` |
| Scope type | Health Status |
| Scopes | `On track`, `Needs attention`, `At risk` |
| Filters | Labels: `priority::must`, `priority::should` |

### Scope Details

| Scope | Description | When to Use |
|-------|-------------|-------------|
| On track | Epic is progressing as planned. No blockers or risks currently impacting it. | Default state for all Epics at the start of the project. |
| Needs attention | Epic has minor risks or delays that require monitoring but are not yet critical. | When a risk is identified or a story slips by one sprint. |
| At risk | Epic is significantly behind schedule or has major blockers that threaten completion. | When an Epic cannot be completed within its target milestone without intervention. |

### Rationale

This board provides a health view of all active Epics. It allows the team to quickly identify which Epics need attention and which are at risk. Health status is reviewed during Sprint Reviews and updated as needed.

### Usage Guidelines

- During Sprint Reviews, the team reviews the health of each Epic and updates the health status if necessary.
- If an Epic moves to `Needs attention` or `At risk`, the Tech Lead and Product Owner discuss mitigation.
- Mitigation actions are documented in the Risk Register if applicable.

---

# Issue Boards

## Board 1: Qatu - Kanban

### Configuration

| Field | Value |
|-------|-------|
| Name | `Qatu - Kanban` |
| Scope type | Labels (`status::`) |
| Scopes | `status::todo`, `status::in-progress`, `status::review`, `status::done` |
| Default Open/Closed scopes | **Removed** |
| Filters | None (all issues visible) |

### Scope Details

| Scope | Label | Description | WIP Limit (Recommended) |
|-------|-------|-------------|-------------------------|
| To Do | `status::todo` | Not started. Item is in the backlog and ready to be picked up. | No limit |
| In Progress | `status::in-progress` | Currently being worked on. | 2 per team member (max 8 for 4 members) |
| Review | `status::review` | In code review or awaiting feedback. | 4 |
| Done | `status::done` | Completed and meets the Definition of Done. | No limit |

### Rationale

The default Open/Closed scopes in GitLab do not reflect the team's Scrumban workflow. Removing them and using `status::` labels instead provides a true Kanban view of the workflow: To Do, In Progress, Review, Done. This aligns with the Scrumban methodology adopted by the team (Scrum ceremonies + Kanban board).

Scoped labels (`status::todo`, etc.) are mutually exclusive in GitLab, meaning an issue can only have one `status::` label at a time. This ensures that each issue appears in exactly one column of the board.

### WIP Limits

The team adopts WIP (Work In Progress) limits to prevent bottlenecks and encourage flow:

- **In Progress:** A team member should not have more than 2 issues in progress at once. Across the team, no more than 8 issues should be in progress.
- **Review:** No more than 4 issues should be in review at once. If the review column exceeds this, team members should prioritize reviewing over starting new work.

WIP limits are recommendations, not hard blocks. If a limit is exceeded, the team discusses the cause during the next Daily Scrum.

### Additional Scope: Blocked (Optional)

A fifth scope can be added for blocked issues:

| Scope | Label | Description |
|-------|-------|-------------|
| Blocked | `status::blocked` | Cannot proceed due to a dependency, blocker, or impediment. |

If added, the board has five columns: To Do, In Progress, Review, Blocked, Done. The `status::blocked` label is mutually exclusive with other `status::` labels, so blocked issues move to this column and leave it when unblocked.

**Recommendation:** Add the Blocked column only if blocked issues become frequent. Initially, use the `blocked` special label and keep the issue in its current status column.

### Usage Guidelines

- When a team member starts working on an issue, they move it to `In Progress` by applying the `status::in-progress` label.
- When the work is ready for review, they apply `status::review`.
- When the review is complete and the Definition of Done is met, they apply `status::done`.
- The board is reviewed during Daily Scrums to identify bottlenecks and adjust priorities.
- The Product Owner reviews the board during Sprint Reviews to confirm progress.

---

## Board Access and Permissions

- Both Epic Boards and the Issue Board are created at the subgroup level.
- All team members have access to view and edit the boards.
- The Product Owner (practitioner) has read access to the boards.
- The Scrum Master for the sprint is responsible for ensuring the boards are up to date.
- The Tech Lead is responsible for maintaining the board configurations if changes are needed.

## Board Maintenance

- Board configurations are documented in this page and kept in sync with GitLab.
- If a new label is added that should be a scope (e.g., a new `status::` value), this page and the GitLab board are updated.
- If a board is deleted or recreated, follow the instructions at the top of this page to restore it.
- Board changes are communicated to the team during the next Daily Scrum or Sprint Planning.

## References
- Methodology/Labels
- Methodology/Epics-and-Milestones
- Methodology/Scrum-and-Scrumban
- Artifacts/Product-Backlog
- Artifacts/Epics
- GitLab Boards documentation: https://docs.gitlab.com/ee/user/project/issue_board.html
- GitLab Epic Boards documentation: https://docs.gitlab.com/ee/user/group/epics/epic_boards.html
- GitLab Scoped Labels documentation: https://docs.gitlab.com/ee/user/project/labels.html#scoped-labels