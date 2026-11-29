---
title: ADR-030-Time-Zone-Handling
---
# ADR-030: Time Zone Handling

## Status
Accepted

## Date
2026-11-29

## Context
Qatu Marketplace stores timestamp fields as database instants and exposes ISO-style timestamps in API responses. The profile model includes a `locale` field defaulting to `en`, but it does not currently store a time-zone preference. Localizing API timestamps would make DTO values vary by request or user settings and blur the distinction between canonical data and presentation.

The team needs a consistent policy for locale and time-zone selection, safe fallback behavior, daylight-saving transitions, and formatting responsibilities across API and web clients.

## Decision
Adopt the policy defined in [SP-29: Time Zone Handling](../../Methodology/Spikes-and-PoC/SP-29-Time-Zone-Handling): preserve timestamps as canonical instants and localize only for user-facing presentation.

- Persist timestamps as UTC-compatible instants. Serialize API/DTO timestamps in ISO-8601 UTC form with a `Z` suffix. API responses must not contain locale-formatted timestamp strings.
- Keep presentation in the client. The web client uses a shared formatter with explicit locale, IANA time zone, and formatting options; it does not display API timestamps by manually adjusting offsets.
- Resolve locale in this order: valid saved profile locale, valid browser locale, then `en`. Locale determines presentation conventions, not a time zone.
- Resolve time zone in this order: valid explicit user time-zone preference when available, the browser's resolved IANA time zone, then `UTC`. The current profile model has no time-zone field; adding one is deferred until a persistent cross-device preference is required.
- If a locale or zone is missing or invalid, continue to the next valid fallback. Never allow invalid presentation settings to change or invalidate the canonical API timestamp.
- API datetime inputs representing instants must include `Z` or an explicit UTC offset and be normalized to UTC. Do not interpret timezone-naive datetime strings as instants.
- Use IANA time-zone rules for daylight-saving transitions. For future local schedules (not ordinary event timestamps), require an explicit zone and a defined policy for nonexistent or repeated local times.
- Avoid localized timestamp strings in API payloads. If a future API feature creates user-facing text, it must receive explicit locale/time-zone settings and use the documented formatter options rather than silently choosing server defaults.

This decision requires no new dependency or immediate profile schema change.

## Consequences

### Positive
- API timestamp values remain stable, sortable, cacheable, and suitable for non-browser consumers.
- The client can respect user language and local time without duplicating time-zone arithmetic.
- A consistent locale/time-zone fallback policy avoids invalid settings breaking timestamp display.
- IANA rules correctly handle daylight-saving changes and historical offsets.

### Negative
- Each presentation client must apply the shared formatting policy rather than assuming API timestamps are already localized.
- A persistent time-zone preference across devices will require a separately scoped profile/API change.
- Locale-sensitive display can vary slightly with browser internationalization data versions; canonical UTC API values remain the source of truth.

## Alternatives Considered
- **Localize timestamps in API DTOs:** Rejected because it makes the contract user-dependent and complicates clients, caching, and machine use.
- **Infer a time zone from locale:** Rejected because locale does not uniquely determine a time zone.
- **Store a time-zone preference immediately:** Deferred because the current profile model has no such field and cross-device preference management is outside this decision's scope.
- **Use fixed UTC offsets or manual daylight-saving calculations:** Rejected because offsets change by date and jurisdiction; IANA time-zone rules are the correct basis for conversion.

## References
- [SP-29: Time Zone Handling](../../Methodology/Spikes-and-PoC/SP-29-Time-Zone-Handling)
- [Data Model](../Data-Model)
- [API Design](../API-Design)
- [ADR-012: Auth Session (HttpOnly Cookies)](ADR-012-Auth-Session-HttpOnly)
