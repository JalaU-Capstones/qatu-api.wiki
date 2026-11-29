---
title: Audit-Logging-OpenAPI-Contract
---
# Audit Logging OpenAPI Contract

## Purpose
This page defines the read-only administrator contract for querying audit records. It follows the API envelope, authentication, and pagination conventions in [API Design](API-Design), and the storage and privacy decisions in [ADR-031: Audit Logging](ADR/ADR-031-Audit-Logging).

## Endpoint
`GET /v1/admin/audit-logs`

Only authenticated administrators may query audit records. The API verifies the caller's `admin` role server-side; authenticated callers without that role receive `403 Forbidden`. The endpoint returns sanitized records from the authoritative database. It does not expose file paths, raw request bodies, IP addresses, user agents, cookies, tokens, or secrets.

## OpenAPI 3.0.3 Specification

```yaml
openapi: 3.0.3
info:
  title: Qatu Marketplace Audit Logging API
  version: 1.0.0
  description: Read-only administrator access to sanitized audit records.
servers:
  - url: /v1
tags:
  - name: Audit Logs
    description: Administrator-only audit record queries.
paths:
  /admin/audit-logs:
    get:
      tags:
        - Audit Logs
      operationId: listAuditLogs
      summary: List audit records
      description: >
        Returns sanitized audit records in descending created_at and id order.
        Requires an authenticated principal with the server-verified admin role.
        The from bound is inclusive and the to bound is exclusive. If both are
        provided, from must be earlier than to. The file-log sink is not queried.
      security:
        - SessionCookie: []
        - BearerAuth: []
      parameters:
        - name: actor_id
          in: query
          description: Filter by the profile UUID that initiated the event. Null-actor events are not matched.
          required: false
          schema:
            type: string
            format: uuid
        - name: event_type
          in: query
          description: Filter by an allowlisted event category.
          required: false
          schema:
            type: string
            enum:
              - security.authentication
              - security.authorization
              - security.account
              - business.state
              - admin.mutation
              - admin.export
        - name: action
          in: query
          description: Exact, case-sensitive filter for an allowlisted action code.
          required: false
          schema:
            type: string
            enum:
              - authentication.succeeded
              - authentication.failed
              - role.assigned
              - role.revoked
              - authorization.denied
              - account.status.changed
              - account.security.changed
              - order.status.changed
              - payment.status.changed
              - admin.resource.changed
              - admin.data.exported
        - name: entity_type
          in: query
          description: Exact filter for the affected resource type.
          required: false
          schema:
            type: string
            minLength: 1
            maxLength: 64
        - name: entity_id
          in: query
          description: Filter by the affected resource UUID.
          required: false
          schema:
            type: string
            format: uuid
        - name: from
          in: query
          description: Inclusive lower bound for created_at. Must be an RFC 3339 date-time with Z or an explicit UTC offset.
          required: false
          schema:
            type: string
            format: date-time
        - name: to
          in: query
          description: Exclusive upper bound for created_at. Must be an RFC 3339 date-time with Z or an explicit UTC offset.
          required: false
          schema:
            type: string
            format: date-time
        - name: page
          in: query
          description: One-based page number. Pages beyond the final page return an empty data array.
          required: false
          schema:
            type: integer
            minimum: 1
            default: 1
        - name: per_page
          in: query
          description: Number of records per page.
          required: false
          schema:
            type: integer
            minimum: 1
            maximum: 100
            default: 20
      responses:
        "200":
          description: Audit records matching the filters.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/AuditLogListResponse"
              example:
                data:
                  - id: 1842
                    actor_id: 7f4f04ef-4e31-4c63-8ac0-0cd28d7902b6
                    event_type: business.state
                    action: order.status.changed
                    entity_type: order
                    entity_id: 9449d950-d514-44da-a50f-132da5160001
                    outcome: success
                    changes:
                      status:
                        from: pending
                        to: confirmed
                    created_at: "2026-11-29T18:35:12.000Z"
                meta:
                  page: 1
                  per_page: 20
                  total: 1
                  total_pages: 1
                  timestamp: "2026-11-29T18:35:12.050Z"
        "400":
          description: Invalid filter, pagination value, or date range.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorResponse"
              example:
                error:
                  code: VALIDATION_ERROR
                  message: Invalid query parameters
                  details:
                    - field: from
                      message: from must be earlier than to
                meta:
                  timestamp: "2026-11-29T18:35:12.050Z"
        "401":
          description: Authentication is missing or invalid.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorResponse"
              example:
                error:
                  code: UNAUTHORIZED
                  message: Authentication is required
                meta:
                  timestamp: "2026-11-29T18:35:12.050Z"
        "403":
          description: The authenticated caller does not have the admin role.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorResponse"
              example:
                error:
                  code: FORBIDDEN
                  message: Insufficient permissions
                meta:
                  timestamp: "2026-11-29T18:35:12.050Z"
        "500":
          description: The audit query failed unexpectedly. Internal details are not returned.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorResponse"
              example:
                error:
                  code: INTERNAL_SERVER_ERROR
                  message: An unexpected error occurred
                meta:
                  timestamp: "2026-11-29T18:35:12.050Z"
components:
  securitySchemes:
    SessionCookie:
      type: apiKey
      in: cookie
      name: access_token
      description: Backend-managed HttpOnly session cookie.
    BearerAuth:
      type: http
      scheme: bearer
      description: Transitional bearer-token authentication described in API Design.
  schemas:
    AuditLogListResponse:
      type: object
      required:
        - data
        - meta
      properties:
        data:
          type: array
          items:
            $ref: "#/components/schemas/AuditLogEntry"
        meta:
          $ref: "#/components/schemas/PaginationMeta"
    AuditLogEntry:
      type: object
      description: Sanitized audit entry. Sensitive sink-only fields are never returned.
      required:
        - id
        - action
        - entity_type
        - created_at
      properties:
        id:
          type: integer
          format: int64
        actor_id:
          type: string
          format: uuid
          nullable: true
        event_type:
          type: string
          nullable: true
          enum:
            - security.authentication
            - security.authorization
            - security.account
            - business.state
            - admin.mutation
            - admin.export
        action:
          type: string
        entity_type:
          type: string
        entity_id:
          type: string
          format: uuid
          nullable: true
        outcome:
          type: string
          nullable: true
          enum:
            - success
            - failure
            - denied
        changes:
          type: object
          description: Allowlisted, sanitized field changes only; never raw request data or secrets.
          additionalProperties: true
        created_at:
          type: string
          format: date-time
          description: UTC timestamp serialized with a Z suffix.
    PaginationMeta:
      type: object
      required:
        - page
        - per_page
        - total
        - total_pages
        - timestamp
      properties:
        page:
          type: integer
          minimum: 1
        per_page:
          type: integer
          minimum: 1
          maximum: 100
        total:
          type: integer
          minimum: 0
        total_pages:
          type: integer
          minimum: 0
        timestamp:
          type: string
          format: date-time
    ErrorResponse:
      type: object
      required:
        - error
        - meta
      properties:
        error:
          type: object
          required:
            - code
            - message
          properties:
            code:
              type: string
            message:
              type: string
            details:
              type: array
              items:
                type: object
                properties:
                  field:
                    type: string
                  message:
                    type: string
        meta:
          type: object
          required:
            - timestamp
          properties:
            timestamp:
              type: string
              format: date-time
```

## Contract Notes
- `event_type` and `action` values are limited to the allowlist in the [Implementation Plan](Audit-Logging-Implementation-Plan). Legacy records may have a null `event_type` or `outcome` until existing rows are safely classified.
- `from` is inclusive and `to` is exclusive; if both are supplied, `from` must be earlier than `to`.
- Results use `created_at DESC, id DESC` for deterministic ordering. Pagination uses the shared `page` and `per_page` conventions.
- The response intentionally omits `ip_address` and `user_agent` from the existing data model, along with file paths and any raw or secret-bearing values.
- File-sink failures do not change this read endpoint's response. Unexpected database query failures map to the standard `500` response.

## References
- [Audit Logging Implementation Plan](Audit-Logging-Implementation-Plan)
- [API Design](API-Design)
- [Data Model](Data-Model)
- [ADR-031: Audit Logging](ADR/ADR-031-Audit-Logging)
- [SP-30: Audit Logging](../Methodology/Spikes-and-PoC/SP-30-Audit-Logging)
