---
title: Sprint-01-Retrospective
---
# Sprint 01 Retrospective

## Sprint Details

| Field | Value |
|-------|-------|
| Sprint Number | 1 |
| Date | 2026-10-13 |
| Facilitator | Alejandro Botina (@CodeWithBotinaOficial) |
| Format | Padlet Board (Asynchronous) + Team Interaction (Synchronous) |
| Board Link | [Padlet - Sprint 1 Retrospective](https://padlet.com/agustinmounier4/retrospective-sprint-1-s024guza1qh5080n6vt9) |

## Process Update: Moving to Padlet

Starting from Sprint 1, the team has adopted **Padlet** as the primary tool for asynchronous retrospectives. 

**New Workflow:**
1. **Asynchronous Input:** Before the Retrospective ceremony, each team member adds their perspectives to the Padlet board under three columns: *What Went Well*, *What Should be Improved*, and *Action Items*.
2. **Team Interaction (Synchronous):** During the Retrospective ceremony, the team reviews the Padlet board together. This is not just a reading session; it is an interactive discussion where we clarify points, debate improvements, and agree on the final action items.
3. **Documentation:** The outcomes are then documented in this Wiki page for future reference.

## Retrospective Board Summary

### 🟢 What Went Well (Continue Doing)

| Member | Insight |
|--------|---------|
| **Alejandro Botina** | **Solid technical definition established before even starting.** We successfully clarified decisions regarding architecture, databases, authentication, and tools through spikes and ADRs, which gave us direction from day one. |
| **Gabriel Mamani** | **Organization.** We were well organized thanks to the support of the Wiki. |
| **Leonardo Pitre** | **The work that was done with the Wiki.** It served as a strong central hub for our documentation. |
| **Agustin Mounier** | **Clarification in technologies.** Having the technologies set up made it easier to understand them, or at least outline which areas needed attention. |

### 🔴 What Should Be Improved (Stop or Change)

| Member | Insight |
|--------|---------|
| **Agustin Mounier** | **Product Definitions.** Although it represents a fast pace in the development process, I personally consider that the majority (if not all) of the technical aspects were defined without a previous group discussion, which I think would make the group experience richer. |
| **Alejandro Botina** | **Alignment of conventions.** Things like folder structure (e.g., `.docs/` vs. `docs/`) remind us to confirm agreements before making changes so we don't break the team's shared references. |
| **Gabriel Mamani** | **Communication.** We should communicate better when it comes to the daily reports; sometimes they don't come through. I understand the reasons, but we should let the team know so they don't end up waiting. |
| **Leonardo Pitre** | **Product slicing.** The way the products (user stories) are defined is wrong—they are too big. They should be smaller or more specific to improve flow. |

### 🔵 Action Items (Start Doing)

| Action Item | Owner | Context |
|-------------|-------|---------|
| **Establish API contracts before implementation.** | Alejandro Botina | Define response schemas and routes so that frontend and backend can proceed in parallel without blockers. |
| **Improve communication.** Establish a rule that if someone is going to be absent or late for a daily meeting, they must notify the team via chat and submit a written report before the meeting to avoid delays. | Gabriel Mamani | Daily meetings attendance and preparedness. |
| **Work more as a team.** We are trying to simulate a professional environment, but we are still students. We should try to communicate more directly and lean on each other. | Agustin Mounier | General team collaboration and communication. |

## Team Interaction & Consensus

During the synchronous review of the Padlet board, the team discussed the following key points:

1. **API Contracts (Alejandro):** The team agreed that moving forward, the OpenAPI specification (US-31) must be approved *before* writing backend controllers or frontend views. This directly addresses Agustin's concern about lack of prior discussion and Leonardo's concern about oversized stories.
2. **Communication Rules (Gabriel):** The rule regarding Daily meetings was formally accepted. If a member cannot attend, a written update must be posted in Teams before the start of the meeting.
3. **Teamwork (Agustin):** The team acknowledged the stress of the fast pace but agreed to use the Daily Scrums to voice blockers earlier, rather than keeping them silent.
4. **Story Slicing (Leonardo):** The team will review the upcoming Sprint 2 backlog and ensure that no story exceeds 8 Story Points. If a story is larger, it will be broken down into smaller, more specific tasks.

## Next Steps

- The Scrum Master for Sprint 2 (Agustin Mounier) will ensure the Padlet board for Sprint 2 is created and shared before the next ceremony.
- The new communication rules and API contract first approach will be added to the `Team/Working-Agreements` page.
- The backlog for Sprint 2 will be reviewed to ensure stories are appropriately sliced.

## References
- [Sprint 1](Sprints/Sprint-01)
- [Sprint 2](Sprints/Sprint-02)
- [Padlet Board - Sprint 1](https://padlet.com/agustinmounier4/retrospective-sprint-1-s024guza1qh5080n6vt9)
- [Artifacts/Meeting-Notes](Artifacts/Meeting-Notes)