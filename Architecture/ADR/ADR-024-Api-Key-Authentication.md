---
title: ADR-024-Api-Key-Authentication
---
# ADR-024: API Key Authentication

## Status
Accepted

## Date
2026-11-18

## Context
Third-party machine integrations may need authorized API access, while user sessions already use Supabase Auth and backend-managed HttpOnly cookies (ADR-012). An API key must not become an unrestricted substitute for user identity, authorization, or RLS. US-26 also calls for rate limiting and secure headers.

## Decision
Adopt **high-entropy, scoped API keys as a separate machine-to-machine credential**, with issuance and endpoint enablement gated by a concrete integration use case. API keys do not replace browser sessions or create a Supabase user session.

- Generate at least 256 bits of cryptographic randomness. Return the full secret once in a format such as `qatu_live_<key-id>_<secret>`.
- Store the public key ID, SHA-256 digest of the secret, owner, allowlisted scopes, creation/expiry/revocation timestamps, and last-used metadata. Never store or log the plaintext secret; compare digests in constant time.
- Accept keys only in an `X-API-Key` header, never in URLs or query parameters. Redact the header from request logs.
- Enforce endpoint authorization, object ownership, and RLS independently of key validity. Apply per-key and per-IP rate limits and record key lifecycle/security events without logging secrets.
- Support overlapping keys for rotation and immediate revocation.
- Initially allow only explicitly approved, non-sensitive read scopes such as public catalog and category reads. Do not grant admin, personal, order, payment, or mutation scopes by default.

This decision is based on [SP-23: API Key Authentication](../../Methodology/Spikes-and-PoC/SP-23-Api-Key-Authentication) and complements [ADR-012: Auth Session (HttpOnly Cookies)](ADR-012-Auth-Session-HttpOnly).

## Consequences

### Positive
- Machine credentials can be independently scoped, rotated, revoked, attributed, and rate-limited.
- A key compromise does not require invalidating a human user's session.
- Hash-at-rest storage and one-time secret display reduce impact of database disclosure.

### Negative
- Requires secure issuance, storage, lifecycle APIs, audit events, and key-specific limits before keys can be enabled.
- A leaked key remains a bearer credential until expiry or revocation.
- Scope and RLS enforcement must remain consistent as APIs evolve.
- No third-party access is enabled by this ADR alone; implementation must be separately reviewed and tested.

## Alternatives Considered
- **Reuse browser cookies or user passwords:** rejected because automation should not depend on interactive credentials.
- **OAuth client credentials:** deferred until an integration ecosystem justifies a full authorization-server/client-registration flow.
- **Unrestricted static API key:** rejected because it creates excessive blast radius and weak attribution.

## References
- [SP-23: API Key Authentication](../../Methodology/Spikes-and-PoC/SP-23-Api-Key-Authentication)
- [ADR-012: Auth Session (HttpOnly Cookies)](ADR-012-Auth-Session-HttpOnly)
- [API Design](../API-Design)
- [Security](../Security)
