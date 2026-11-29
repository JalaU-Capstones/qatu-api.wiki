---
title: SP-29-Time-Zone-Handling
---
# Spike SP-29: Time Zone Handling

## Objective
Define how Qatu Marketplace stores, transports, and presents timestamps across the API and web client while respecting user locale and time-zone preferences.

## Timebox
- Date: 2026-11-29
- Scope: Review the existing profile locale and API timestamp conventions, compare formatting responsibilities, and define fallback and daylight-saving behavior.

## Participants
- Not recorded (documentation-only investigation).

## Context
The profile model includes a `locale` value defaulting to `en`, while API examples represent response timestamps with UTC `Z` suffixes. A locale controls language and regional formatting conventions; it does not uniquely identify a user's time zone. Rendering localized values in API DTOs would also make the wire contract depend on the caller's preferences.

## Options Considered

### Option A — Localize timestamps in the API
- **Pros:** Responses can be ready to display and may look consistent across clients.
- **Cons:** Couples API output to locale and time-zone inputs; harms stable serialization, caching, sorting, and machine-to-machine use; makes clients with different preferences harder to support.

### Option B — Store and return UTC instants; localize in the client (Recommended)
- **Pros:** Preserves one canonical representation and lets each client render for the user's locale and time zone; uses built-in internationalization support.
- **Cons:** Every presentation client must use the shared formatting policy rather than display raw timestamps.

### Option C — Store each user's locale and IANA time zone and use both in all layers
- **Pros:** Carries a preference across devices and can support server-generated user-facing content.
- **Cons:** Requires a time-zone profile field and preference management not present in the current model; must not be used to localize machine-facing API DTOs.

## Investigation

### Findings
1. The existing profile model contains `locale` but no separate time-zone preference. Its locale default is `en`. See [Data Model](../../Architecture/Data-Model).
2. The API design examples already represent response timestamps as ISO-8601 UTC strings ending in `Z`. See [API Design](../../Architecture/API-Design).
3. Locale and time zone are separate presentation inputs. Use locale for language, calendar, and formatting conventions; use a valid IANA time-zone identifier to select the local wall-clock representation.
4. Browser internationalization APIs can provide a client locale and resolved time zone, and format an instant with an explicit locale and time zone. IANA zones account for offset changes, including daylight-saving transitions, unlike a fixed offset.
5. Date-only values and future local schedules are not interchangeable with instants. A local scheduled time must include an explicit IANA zone and a policy for ambiguous or nonexistent times.

## Recommendation
Adopt Option B. Persist event instants as UTC-compatible database instants and serialize timestamps in API/DTOs as ISO-8601 UTC strings with a `Z` suffix. The web client owns user-facing formatting and uses one shared formatter with explicit options:

- Locale precedence: valid saved profile locale, valid browser locale, then `en`.
- Time-zone precedence: valid explicit user time-zone preference when available, the browser's resolved IANA time zone, then `UTC`.
- Do not infer a time zone from locale alone. The current profile has no time-zone field; adding a persisted preference is deferred until cross-device preference support is required.
- If a locale or time-zone identifier is absent or invalid, fall back according to the precedence above rather than returning a localized value from the API.
- Require an explicit offset or `Z` for API datetime inputs representing instants; normalize accepted values to UTC. Do not silently interpret timezone-naive datetime strings as local time.
- Use IANA time zones and standard internationalization formatting; do not calculate daylight-saving offsets manually. For user-entered future wall-clock schedules, require a zone and define how repeated or skipped local times are resolved.
- Keep API timestamps locale-neutral. Any future server-generated human-facing content must receive explicit locale/time-zone settings and use the same documented formatting options as the web client.

This recommendation forms the basis for [ADR-030: Time Zone Handling](../../Architecture/ADR/ADR-030-Time-Zone-Handling).

## Decision
**Accepted.** See ADR-030.

## Date
2026-11-29

## References
- [ADR-030: Time Zone Handling](../../Architecture/ADR/ADR-030-Time-Zone-Handling)
- [Data Model](../../Architecture/Data-Model)
- [API Design](../../Architecture/API-Design)
- [ADR-012: Auth Session (HttpOnly Cookies)](../../Architecture/ADR/ADR-012-Auth-Session-HttpOnly)
