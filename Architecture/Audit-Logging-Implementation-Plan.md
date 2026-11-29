---
title: Audit-Logging-Implementation-Plan
---
# Audit Logging Implementation Plan

## Purpose
Provide a backend implementation sequence for the decisions in [SP-30: Audit Logging](../Methodology/Spikes-and-PoC/SP-30-Audit-Logging) and [ADR-031: Audit Logging](ADR/ADR-031-Audit-Logging). Implement this as a vertical slice in `qatu-api`, following the existing Onion/Clean Architecture and dependency-injection conventions.

## Scope and Existing Design
The [Data Model](Data-Model) already documents `public.audit_logs` with a `bigint` identity, nullable `actor_id`, `action`, `entity_type`, `entity_id`, `changes`, `created_at`, and admin-only select RLS. Extend the existing table/migrations as needed; do not create a duplicate audit table.

The read contract is [GET /v1/admin/audit-logs](Audit-Logging-OpenAPI-Contract). The database is the authoritative audit record. The JSON Lines file sink is an operational mirror and must never be a prerequisite for committing a core business transaction.

## Implementation Sequence

### 1. Reconcile and migrate the audit schema
1. Inspect Sequelize migrations/models and current writers before changing the schema; the data-model page may describe a target state not yet present in migrations.
2. Keep the existing table name and conventions. Add nullable `event_type`, `outcome`, and `request_id` columns if missing. Use `text` values constrained to the approved event/outcome catalog, `text` for request IDs, the existing `bigint` identity, `created_at timestamptz`, and existing actor/resource columns.
3. Keep `actor_id` nullable for security events where the caller cannot be identified. Preserve legacy rows; do not fabricate event types or outcomes. New application writes must provide valid catalog values.
4. Ensure indexes cover the existing actor, action, and resource filters plus `event_type` and time-ordered pagination. Add indexes only where missing and validate the final query plan.
5. Keep database writes server-side and append-only through the application path. Preserve the existing admin-only SELECT RLS policy and verify database authorization in addition to the API role guard.
6. Do not populate or return the existing `ip_address` and `user_agent` fields by default. Review existing use and retention before deciding whether a separate migration should remove them.

### 2. Define the domain event and application ports
1. Define a framework-independent audit event value object with the database/API fields: actor ID (nullable), event type, action, resource type/ID, outcome, UTC event time, request ID, and allowlisted changes.
2. Define an `AuditLogRepository` port for transactional append and filtered, paginated reads. Keep Sequelize types and HTTP request/response types out of the domain/application contracts.
3. Define an `AuditFileSink` port for writing a sanitized event after the database transaction commits.
4. Add application use cases such as `RecordAuditEvent` and `ListAuditLogs`, with constructor-injected repository, transaction/unit-of-work, and sink dependencies. Keep controllers and persistence details outside these use cases.

### 3. Implement database persistence and transaction behavior
1. Implement the repository in `src/infrastructure/persistence/repositories/` and its Sequelize model in `src/infrastructure/persistence/models/`.
2. For audited business mutations, append the audit row in the same database transaction as the state change, as required by ADR-031. A required database audit insert failure rolls back that transaction and must not be reported as a successful mutation.
3. For standalone security outcomes that have no business transaction, persist the audit event through the same authoritative repository. Define failure handling per the affected use case without returning a false successful audit result or exposing sensitive details.
4. Use parameterized query/repository filters, a deterministic `created_at DESC, id DESC` order, and bounded `page`/`per_page` values.

### 4. Implement the sanitized JSON Lines file sink
1. Implement the `AuditFileSink` adapter under the existing infrastructure logging boundary, using the existing structured logger/runtime facilities; do not add a package just for this sink.
2. Serialize one sanitized JSON object per line. Apply an allowlist-based sanitizer before either sink so the file and database records share the same approved event data.
3. Never write passwords, access or refresh tokens, cookies, authorization headers, raw secrets, raw request/response bodies, payment credentials, or unfiltered user-provided strings. Do not write IP or user-agent values by default.
4. Configure the destination through a deployment-provided setting such as `AUDIT_LOG_PATH`; keep the path and log files out of source control. Configure restrictive file permissions, size- or time-based rotation, bounded retention, and access controls through existing deployment/log-management facilities.
5. Emit to the file sink only after the authoritative database commit. Catch and surface sink errors at the infrastructure boundary via the existing operational logger/health alert path, and do not propagate them into the business transaction or turn a committed mutation into an API failure. Use the persisted event ID to reconcile missing file output from the database.
6. Keep database-audit persistence failure separate from file-sink failure: a failed required database audit insert follows the rollback behavior in Step 3; a file-sink outage never rolls back an already committed business transaction.

### 5. Add the explicit event allowlist and exclusions

| Event type | Allowlisted action codes | Capture policy |
|---|---|---|
| `security.authentication` | `authentication.succeeded`, `authentication.failed` | Record authentication outcomes; never record credentials or tokens. |
| `security.authorization` | `role.assigned`, `role.revoked`, `authorization.denied` | Record role changes and denied privileged actions. |
| `security.account` | `account.status.changed`, `account.security.changed` | Record account/security lifecycle changes; never record secret values. |
| `business.state` | `order.status.changed`, `payment.status.changed` | Record consequential state transitions without payment credentials or raw payloads. |
| `admin.mutation` | `admin.resource.changed` | Record allowlisted administrative changes to sensitive resources. |
| `admin.export` | `admin.data.exported` | Record sensitive exports and safe scope metadata only. |

Implement event names as stable codes and route all writers through the same catalog/validator. Do not treat every HTTP request as an audit event. Any new event type requires an explicit addition to this allowlist and its tests.

Exclude:
- Liveness, readiness, and health-check requests.
- Static files and asset fetches.
- Routine catalog and other read requests.
- Cart reads, routine cart updates, notification polling, and other routine polling.
- High-frequency telemetry and infrastructure noise.
- Request/response bodies, headers, cookies, tokens, passwords, raw secrets, and arbitrary user-generated content.

### 6. Implement the admin query vertical slice
1. Add a `ListAuditLogs` input DTO and Joi query schema matching the [OpenAPI contract](Audit-Logging-OpenAPI-Contract): `actor_id`, `event_type`, `action`, `entity_type`, `entity_id`, `from`, `to`, `page`, and `per_page`.
2. Validate UUIDs, bounded string lengths, RFC 3339 date-times with an explicit UTC offset or `Z`, page >= 1, per-page 1–100, and `from < to` when both bounds are present. Interpret `from` as inclusive and `to` as exclusive.
3. Implement a thin controller and route under `/v1/admin/audit-logs`. Apply authentication middleware followed by server-side `requireRole('admin')` middleware before validation/use-case invocation.
4. Return `401` for missing/invalid authentication, `403` for an authenticated non-admin, `400` for invalid query values, `200` with the standard paginated envelope, and generic `500` for unexpected database/query failures.
5. Map database rows to an allowlisted response DTO. Never return `ip_address`, `user_agent`, filesystem paths, raw payloads, or unredacted `changes`.
6. Verify that admin-only RLS remains active for the data access path. UI visibility is not an authorization control.

### 7. Wire and document the vertical slice
1. Register the model, repository, use cases, file sink, controller, and route through the existing composition root using dependency injection.
2. Instrument only the explicitly allowlisted application operations. Keep audit recording out of blanket HTTP logging middleware.
3. Add the endpoint to the implementation OpenAPI document at `src/presentation/docs/openapi.yaml` and keep it consistent with the [contract](Audit-Logging-OpenAPI-Contract).
4. Follow existing API Design, error-handler, and logging conventions; do not expose stack traces or sink failure details to clients.

## Verification Plan

### Unit tests
- Audit-event validation accepts only catalogued event types/outcomes and rejects untrusted extra fields.
- The sanitizer removes or rejects password, token, cookie, authorization-header, secret, raw-body, and IP/user-agent data before either sink.
- `RecordAuditEvent` passes the existing transaction to the repository and invokes the file sink only after commit.
- A file-sink rejection is reported through the operational error path but does not reject the committed use case or cause a rollback.
- Query validation covers every filter, invalid UUID/date values, `from >= to`, pagination bounds, and deterministic sort/filter mapping.
- `ListAuditLogs` does not expose fields omitted from the response DTO.

### Integration tests
- Run the migration against the PostgreSQL Testcontainer and verify append-only persistence and required indexes.
- Verify audit row and business mutation commit together; a database audit-write failure rolls back a required audited mutation.
- Verify the admin query returns the paginated envelope and applies actor, event/action, resource, and date filters.
- Verify missing/invalid authentication returns `401`, authenticated non-admin roles receive `403`, invalid filters receive `400`, and unexpected query failures map to `500`.
- Verify the RLS policy restricts database reads to admins and no browser/client path has direct table access.
- Force the file sink to fail after database commit; assert the business state and audit row remain committed, the API mutation result remains successful, and operational degradation is observable.

## Operational Readiness
- Confirm the file destination is configured outside source control, writable only by the API process, and covered by rotation and bounded retention.
- Add an operator procedure to detect sink degradation and reconcile file output from database event IDs without exposing sensitive fields.
- Monitor database audit persistence separately from file-sink health. Database failures on required audited mutations are transaction failures; file-sink failures are operational degradation and must not break committed business operations.
- Review retention and access controls for both sinks before production enablement.

## References
- [Audit Logging OpenAPI Contract](Audit-Logging-OpenAPI-Contract)
- [SP-30: Audit Logging](../Methodology/Spikes-and-PoC/SP-30-Audit-Logging)
- [ADR-031: Audit Logging](ADR/ADR-031-Audit-Logging)
- [API Design](API-Design)
- [Backend Implementation Guide](Backend-Implementation-Guide)
- [Data Model](Data-Model)
- [Architecture Overview](Overview)
