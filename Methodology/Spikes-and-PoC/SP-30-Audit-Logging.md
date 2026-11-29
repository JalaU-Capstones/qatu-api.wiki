---
title: SP-30-Audit-Logging
---
# Spike SP-30: Audit Logging

## Objective
Define an audit logging approach that supports security investigations and accountability while limiting noise, protecting sensitive data, and keeping admin access restricted.

## Timebox
- Date: 2026-11-29
- Scope: Compare audit storage options and define event selection, authorization, privacy, and sink-failure behavior.

## Participants
- Not recorded (documentation-only investigation).

## Context
Qatu Marketplace needs durable records of security-sensitive, state-changing, and administrative actions. Operational file logs are also needed for support and incident response. Logging every request or recording raw request data would create high-volume noise and increase privacy and credential exposure risks.

## Options Considered

### Option A — Database audit records only
- **Pros:** Durable, queryable, and transactionally coupled to audited application state changes.
- **Cons:** Does not provide a separate structured file stream for operational log collection and rotation.

### Option B — Structured file logs only
- **Pros:** Simple operational collection and rotation; does not add audit queries to the application database.
- **Cons:** Cannot reliably couple an audit record to a domain mutation and is less suitable as the authoritative searchable record.

### Option C — Database records plus sanitized structured file logs (Recommended)
- **Pros:** The database provides durable, queryable audit history; a JSON Lines file stream supports operational handling and rotation.
- **Cons:** Two sinks can temporarily diverge if file logging fails; the database must remain authoritative and file-sink failures must be surfaced.

## Investigation

### Findings
1. Audit coverage should be an explicit allowlist of event types, not blanket request logging. Capture authentication/security outcomes, access or role changes, sensitive account and credential lifecycle changes, consequential business state transitions, administrative mutations, and sensitive exports.
2. Exclude high-volume or low-value events: health and readiness probes, static or asset fetches, routine catalog and other read requests, cart reads/polling, notification polling, and high-frequency telemetry. Ordinary reads and routine cart changes are not audit events unless a separately approved security requirement applies.
3. Admin access to audit records must be enforced by server-side authorization using the authenticated `admin` role. A non-admin request receives `403 Forbidden`; hiding a link in the client is not an authorization control.
4. A minimal event record can include a stable event ID, UTC occurrence time, actor ID when known, action, resource type and opaque ID, outcome, request/correlation ID, and allowlisted metadata. Do not retain raw request/response bodies or unrestricted error text.
5. Apply one allowlist-based sanitizer before either sink. Passwords, access or refresh tokens, cookies, authorization headers, raw secrets, and sensitive payment or personal data must never be written to either sink.
6. Store the database record in the same transaction as the audited state change where possible. Treat the database as authoritative; a file-sink failure must be visible and recoverable without falsely implying that an uncommitted database audit record exists.
7. Emit the sanitized event to a dedicated structured JSON Lines file stream with restrictive permissions, size- or time-based rotation, and bounded, policy-controlled retention. Use existing logging and deployment facilities; do not add a dependency solely for audit logging.

## Recommendation
Adopt Option C with the database as the authoritative audit store and a sanitized, structured file stream as the operational counterpart:

- Record only documented, allowlisted security-, state-, and admin-sensitive events. Do not audit every route or routine read.
- Require authenticated `admin` role authorization for all audit-log queries and exports. Return `403 Forbidden` for authenticated non-admins.
- Write an audit database row in the same transaction as an audited mutation whenever the mutation is transactional. If that required database write fails, roll back the mutation and do not return success.
- Mirror the same sanitized event to a dedicated JSON Lines file with rotation and bounded retention. Surface file-sink failures through existing operational health/alerting and reconcile the file stream from authoritative database records when needed.
- Record event IDs and request/correlation IDs for tracing without logging secrets, cookies, tokens, raw payloads, or unfiltered user-controlled content.

This recommendation forms the basis for [ADR-031: Audit Logging](../../Architecture/ADR/ADR-031-Audit-Logging).

## Decision
**Accepted.** See ADR-031.

## Date
2026-11-29

## References
- [ADR-031: Audit Logging](../../Architecture/ADR/ADR-031-Audit-Logging)
- [ADR-024: API Key Authentication](../../Architecture/ADR/ADR-024-Api-Key-Authentication)
- [ADR-030: Time Zone Handling](../../Architecture/ADR/ADR-030-Time-Zone-Handling)
- [API Design](../../Architecture/API-Design)
