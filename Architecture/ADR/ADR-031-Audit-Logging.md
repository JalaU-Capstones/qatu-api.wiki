---
title: ADR-031-Audit-Logging
---
# ADR-031: Audit Logging

## Status
Accepted

## Date
2026-11-29

## Context
Qatu Marketplace needs to investigate security events and consequential account, business-state, and administrative changes. A reliable audit trail must be queryable and associated with state changes, while operational file logs must remain structured, rotatable, and safe to retain. Logging all requests or raw payloads would add noise and risk exposing credentials or personal data.

## Decision
Adopt the dual-sink approach from [SP-30: Audit Logging](../../Methodology/Spikes-and-PoC/SP-30-Audit-Logging). The database is the authoritative audit record; a sanitized JSON Lines file stream is the operational counterpart.

- **Event selection:** Audit an explicit allowlist of security-sensitive outcomes, access and role changes, sensitive account or credential lifecycle changes, consequential business-state transitions, administrative mutations, and sensitive data exports. Do not use blanket request logging.
- **Noise exclusion:** Exclude health/readiness probes, static and asset fetches, routine catalog and other reads, routine cart reads or polling, notification polling, and high-frequency telemetry. Ordinary reads and routine cart changes are excluded unless separately approved as security-sensitive.
- **Event contents:** Include a stable event ID, UTC timestamp, actor ID when known, action, resource type and opaque ID, outcome, request/correlation ID, and only allowlisted metadata. Do not store raw request/response bodies or unrestricted error strings.
- **Database sink:** Insert the audit row in the same transaction as an audited state mutation whenever possible. If the required database audit write fails, roll back that mutation and do not report success. Treat audit records as append-only through the application path.
- **File sink:** Emit the same sanitized event as structured JSON Lines to a dedicated audit log stream. Apply size- or time-based rotation, bounded retention under the project retention policy, and restrictive file permissions. Use existing logging and deployment facilities without adding a dependency.
- **Sink failure:** The database remains authoritative if file output fails. Surface file-sink failures through existing operational health/alerting and reconcile missing file output from database events. Do not silently report successful file delivery.
- **Admin authorization:** Require an authenticated principal with the server-verified `admin` role for audit-log query and export endpoints. Return `403 Forbidden` to authenticated non-admins; do not rely on client-side visibility controls. Apply the same authorization to any future export path.
- **Redaction and privacy:** Use an allowlist-based sanitizer before writing to either sink. Never log passwords, access or refresh tokens, cookies, authorization headers, raw secrets, payment credentials, or raw user-submitted payloads. Keep personal data to the minimum needed to identify the actor and affected resource.

This decision introduces no new dependency. The database is the source of truth for audit queries and recovery; the file stream supports operational collection and rotation.

## Consequences

### Positive
- Durable audit rows can be queried by authorized administrators and transactionally linked to important state changes.
- A structured file stream supports operational review, rotation, and existing log handling workflows.
- Explicit event selection reduces noise and limits unnecessary personal-data collection.
- Central redaction rules reduce the risk of exposing credentials in either sink.
- Server-side role enforcement protects audit data even if client controls are bypassed.

### Negative
- Audited mutations depend on successful database audit writes and may fail if the authoritative sink is unavailable.
- Database and file sinks can temporarily diverge; the database must support reconciliation and file failures must be monitored.
- Event catalog, retention, access reviews, and rotation policies require ongoing ownership.
- Excluding routine reads means audit logs are not a complete record of every request or user interaction.

## Alternatives Considered
- **Database-only audit records:** Rejected because it omits a separate structured file stream for operational handling.
- **File-only logging:** Rejected because it cannot reliably couple audit records to database state changes and is less suitable as the authoritative query source.
- **Log every request and payload:** Rejected because it creates excessive noise and increases credential and privacy exposure.
- **Expose audit queries to all authenticated users:** Rejected because audit records can contain sensitive actor and resource metadata; access is restricted to admins.

## References
- [SP-30: Audit Logging](../../Methodology/Spikes-and-PoC/SP-30-Audit-Logging)
- [ADR-024: API Key Authentication](ADR-024-Api-Key-Authentication)
- [ADR-030: Time Zone Handling](ADR-030-Time-Zone-Handling)
- [API Design](../API-Design)
