---
title: ADR-021-Cache-Strategy
---
# ADR-021: Cache Strategy

## Status
Accepted

## Date
2026-11-18

## Context
Qatu serves public catalog and category reads as well as authenticated and administrator-only data. A shared cache can improve repeated reads, but it introduces freshness, invalidation, privacy, and operations concerns. The final planned sprint and university-cloud/test deployment do not justify adding a cache service without measured need.

## Decision
Adopt **short-lived HTTP caching only for explicitly public, non-personalized GET responses**, initially catalog and category reads. Use a short configurable freshness period (target 60 seconds) and validators where practical. Authenticated or personalized responses must be `private` or `no-store`; administrator reports remain uncached in the MVP. Never cache authentication/session state, mutations, checkout, orders, payments, or inventory availability. Do not introduce Redis or an in-process application cache in Sprint 7. Reconsider a shared cache only after load measurements and an explicit invalidation and isolation design.

The recommendation is based on [SP-20: Cache Strategy](../../Methodology/Spikes-and-PoC/SP-20-Cache-Strategy).

## Consequences

### Positive
- Avoids a new stateful service and its operational burden.
- Public, safe reads can be reused without personalized data crossing users.
- Short TTL bounds staleness and makes the policy reversible.
- Transactional and security-sensitive data continues to use the authoritative API/database path.

### Negative
- Caching benefits are limited to compliant browser/intermediary behavior.
- Public catalog/category responses can be stale for up to the configured TTL.
- If read load grows, a measured, shared-cache design and invalidation plan will be needed.

## Alternatives Considered
- **No cache:** safest and simplest, but forgoes inexpensive HTTP caching on public reads.
- **In-process memory cache:** rejected because replicas do not share entries and invalidation becomes process-specific.
- **Redis:** rejected for the MVP because it adds a stateful dependency, configuration, monitoring, and failure handling without demonstrated need.
- **Cache admin reports:** rejected for the MVP due sensitivity, freshness, and principal-isolation requirements.

## References
- [SP-20: Cache Strategy](../../Methodology/Spikes-and-PoC/SP-20-Cache-Strategy)
- [API Design](../API-Design)
- [ADR-012: Auth Session (HttpOnly Cookies)](ADR-012-Auth-Session-HttpOnly)
