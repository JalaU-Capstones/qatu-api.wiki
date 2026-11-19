---
title: SP-20-Cache-Strategy
---
# Spike SP-20: Cache Strategy

## Objective
Choose a cache approach for the Sprint 7 MVP and university-cloud/test deployments that improves read performance without adding operational burden or weakening data isolation and consistency.

## Timebox
- Date: 2026-11-18
- Scope: Architecture review and implementation plan; no production cache deployment.

## Participants
- Gabriel Mamani (@Gadrlee)
- Alejandro Botina (@CodeWithBotinaOficial)
- Agustín Mounier (@agusmounier)

## Context
Qatu has public catalog and category reads and administrator-only reporting endpoints. The one-week final planned sprint does not leave room to operate a new stateful service unless evidence shows it is necessary. A cache must never make authenticated data visible to another user or make order, payment, or inventory state appear authoritative after it has changed.

## Options Considered

### Option 1 — No application cache
- **Pros:** No cache invalidation or new dependency; database remains the source of truth.
- **Cons:** Repeated public reads continue to reach the API and database.

### Option 2 — HTTP caching for explicitly public GET responses
- Set short `Cache-Control` lifetimes and validators only for public, non-personalized catalog and category responses.
- **Pros:** No cache service; browser or compliant intermediary can reuse safe responses; easy to disable.
- **Cons:** Benefits depend on client/intermediary behavior; freshness is bounded by the configured TTL.

### Option 3 — In-process memory cache
- **Pros:** Small code footprint and low request latency in a single process.
- **Cons:** Each API replica has a separate cache; restarts discard it; invalidation and authenticated-key partitioning become application responsibilities.

### Option 4 — Redis
- **Pros:** Shared cache across API replicas, with TTL and eviction controls.
- **Cons:** Adds a stateful service, network and secret configuration, monitoring, failure modes, and invalidation work.

## Investigation

### Findings
1. The current scale and Sprint 7 timebox do not establish a need for a shared cache service.
2. HTTP caching is a better fit for public GETs whose responses are not personalized, because it does not introduce another runtime dependency.
3. Admin reports can contain sensitive or rapidly changing aggregates. A shared cache risks stale or cross-principal data; they should remain uncached until a separate design addresses identity-aware keys and invalidation.
4. Authentication/session state, mutations, and order, payment, inventory, and checkout state require authoritative request-time handling and must not be cached.
5. In-memory caching would become inconsistent as soon as the API runs more than one process or replica.

## Recommendation
Adopt **HTTP caching only for explicitly public, non-personalized catalog and category GET responses**, initially with a short configurable freshness window (for example, 60 seconds) and validators where practical. Use `private` or `no-store` for authenticated or personalized responses; do not cache admin reports in the MVP. Never cache auth/session state, mutations, checkout, orders, payments, or inventory availability. Do not add Redis or an in-process application cache in Sprint 7. Revisit Redis only when measured load and a cache invalidation design justify operating it.

This recommendation is the basis for [ADR-021: Cache Strategy](../../Architecture/ADR/ADR-021-Cache-Strategy).

## Decision
**Accepted.** See ADR-021.

## Date
2026-11-18

## References
- [ADR-021: Cache Strategy](../../Architecture/ADR/ADR-021-Cache-Strategy)
- [API Design](../../Architecture/API-Design)
- [ADR-012: Auth Session (HttpOnly Cookies)](../../Architecture/ADR/ADR-012-Auth-Session-HttpOnly)
