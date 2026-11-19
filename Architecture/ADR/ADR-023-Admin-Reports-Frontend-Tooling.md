---
title: ADR-023-Admin-Reports-Frontend-Tooling
---
# ADR-023: Admin Reports Frontend Tooling

## Status
Accepted

## Date
2026-11-18

## Context
US-18 requires administrator-facing sales, users, and products reports. Qatu's client is a Vanilla JavaScript + Vite SPA with MVVM-style views/viewmodels and established `.q-btn`, `.q-glass-panel`, and design-token conventions. A full dashboard framework or visualization dependency would add scope and styling/maintenance cost for a small report surface.

## Decision
Implement the reports using **Vanilla JavaScript views and viewmodels, semantic tables, summary cards, and native CSS/SVG only for simple visual summaries**. Do not add a dashboard framework or charting dependency for the MVP. Visual summaries must have accessible text and table equivalents and reuse the established design-system conventions. Fetch data through the existing API client; admin authorization remains enforced by the API and is not replaced by hiding frontend routes.

This decision follows [SP-22: Admin Reports Frontend Tooling](../../Methodology/Spikes-and-PoC/SP-22-Admin-Reports-Frontend-Tooling).

## Consequences

### Positive
- Preserves the existing Vanilla JS architecture and keeps bundle/dependency overhead low.
- Tables provide a clear, accessible source for report values.
- Existing UI tokens and components remain the visual source of truth.
- A charting library can be reconsidered if later requirements justify its cost.

### Negative
- Complex interactive charts would require additional implementation or a later library decision.
- Native visuals need deliberate accessibility, responsive behavior, and visual testing.

## Alternatives Considered
- **Lightweight charting library:** deferred; not justified by the three initial reports.
- **Full dashboard framework:** rejected as disproportionate to the current scope and stack.
- **Text-only reports:** viable but less useful for rapid comparison; retained as accessible tables alongside summaries.

## References
- [SP-22: Admin Reports Frontend Tooling](../../Methodology/Spikes-and-PoC/SP-22-Admin-Reports-Frontend-Tooling)
- [Frontend Architecture](../Frontend)
- [UI Design System](../UI-Design-System)
- [API Design](../API-Design)
