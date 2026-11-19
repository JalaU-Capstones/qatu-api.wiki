---
title: SP-22-Admin-Reports-Frontend-Tooling
---
# Spike SP-22: Admin Reports Frontend Tooling (Vanilla JS)

## Objective
Select a frontend presentation approach for the sales, users, and products reports in US-18 that fits Qatu's Vanilla JavaScript + Vite architecture and existing visual design system.

## Timebox
- Date: 2026-11-18
- Scope: UI architecture review; report endpoints and production data are not changed by this spike.

## Participants
- Gabriel Mamani (@Gadrlee)
- Alejandro Botina (@CodeWithBotinaOficial)
- Agustín Mounier (@agusmounier)

## Context
The frontend is a Vanilla JavaScript SPA using Vite, MVVM-style views and viewmodels, Bulma/custom tokens, and the `.q-btn` / `.q-glass-panel` design conventions. US-18 consumes administrator-only sales, users, and products reports. The reporting surface should remain understandable and accessible without introducing a second frontend framework.

## Options Considered

### Option 1 — Tables, summary cards, and native CSS/SVG visuals
- **Pros:** No dependency; fits the current stack; accessible tables can remain the data source and charts can be progressively enhanced.
- **Cons:** More manual work for complex chart interactions and responsive visualization.

### Option 2 — Lightweight chart library
- **Pros:** Provides common chart types, axes, and interactions without adopting a full UI framework.
- **Cons:** Adds a dependency and version/security maintenance; accessibility and design-system integration still need deliberate work.

### Option 3 — Full chart/dashboard framework
- **Pros:** Rich dashboard components and interaction patterns.
- **Cons:** Disproportionate bundle, learning, and styling overhead for three reports in a Vanilla JS application.

## Investigation

### Findings
1. US-18 needs a small, bounded set of report views rather than a general analytics workbench.
2. Semantic tables and summary cards can present the underlying values without any charting dependency.
3. Small inline SVG or CSS visual summaries can be added where they materially aid comparison, while preserving a text/table equivalent.
4. All report data is administrator-only. UI concealment is not authorization; API authorization remains the security boundary.
5. Report screens can reuse the existing page/viewmodel organization and `.q-glass-panel`, `.q-btn`, and design tokens.

## Recommendation
Implement the MVP with **Vanilla JS views/viewmodels, accessible semantic tables, summary cards, and native CSS/SVG for only the simplest charts**. Do not add a full dashboard framework or charting dependency for US-18. Reuse `.q-glass-panel`, `.q-btn`, and existing tokens; include text labels and table equivalents for visual summaries. Fetch report data through the existing API client and rely on the admin-protected report endpoints for authorization. Revisit a lightweight chart library only if later reporting requirements need interactive visualizations that native SVG cannot reasonably support.

This recommendation is the basis for [ADR-023: Admin Reports Frontend Tooling](../../Architecture/ADR/ADR-023-Admin-Reports-Frontend-Tooling).

## Decision
**Accepted.** See ADR-023.

## Date
2026-11-18

## References
- [ADR-023: Admin Reports Frontend Tooling](../../Architecture/ADR/ADR-023-Admin-Reports-Frontend-Tooling)
- [Frontend Architecture](../../Architecture/Frontend)
- [UI Design System](../../Architecture/UI-Design-System)
- [API Design](../../Architecture/API-Design)
- [US-18: View Reports](../../Artifacts/Product-Backlog)
