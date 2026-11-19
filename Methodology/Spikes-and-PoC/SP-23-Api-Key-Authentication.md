---
title: SP-23-Api-Key-Authentication
---
# Spike SP-23: API Key Authentication for Third-Party Access

## Objective
Define a least-privilege API key mechanism for future machine-to-machine integrations that complements—not bypasses—Qatu's existing authentication, authorization, rate limiting, and audit controls.

## Timebox
- Date: 2026-11-18
- Scope: Security and data-model design; API key issuance and endpoints are not implemented by this spike.

## Participants
- Gabriel Mamani (@Gadrlee)
- Alejandro Botina (@CodeWithBotinaOficial)
- Agustín Mounier (@agusmounier)

## Context
Qatu currently authenticates user sessions through Supabase Auth and backend-set HttpOnly cookies (ADR-012). US-26 adds rate limiting and secure headers. Third-party integrations need a machine credential, but an API key must not become a bearer credential with unrestricted access to user, admin, order, or payment data.

## Options Considered

### Option 1 — Reuse user session cookies or passwords
- **Pros:** No new credential type.
- **Cons:** Couples integrations to interactive user sessions and exposes human credentials to automation.

### Option 2 — High-entropy, scoped API keys with server-side verification
- **Pros:** Can be independently scoped, rotated, revoked, attributed, and rate-limited.
- **Cons:** Requires key lifecycle APIs, secure secret display, audit events, and storage.

### Option 3 — OAuth client credentials
- **Pros:** Standard token issuance and expiration model for larger integration ecosystems.
- **Cons:** Requires an authorization-server/client-registration flow beyond the current capstone MVP.

## Investigation

### Findings
1. API keys are bearer secrets: possession grants the key's configured authority, so they require high entropy, one-time display, redaction, revocation, and rate limits.
2. Store a random public key identifier for lookup and a cryptographic digest of the secret, never the plaintext key. A high-entropy random secret makes a one-way SHA-256 digest suitable for verification; use constant-time digest comparison.
3. Keys need an owner, explicit allowlisted scopes, creation/expiry/revocation metadata, and last-used/audit information.
4. API-key authentication must be a separate machine principal; it must not fabricate a Supabase user session or disable RLS/object authorization.
5. Browser applications should continue using the cookie + CSRF flow. API keys must not be accepted in query strings, URLs, or browser storage.
6. This review does not establish a need for third-party integrations in the MVP; issuance and endpoint rollout should be gated by a concrete integration use case.

## Recommendation
Adopt **high-entropy, scoped API keys as a future machine-to-machine credential**, not as a replacement for user sessions. Generate at least 256 bits of cryptographic randomness and return the secret only once in a format such as `qatu_live_<key-id>_<secret>`. Store the key ID, SHA-256 digest, owner, scopes, created/expiry/revocation timestamps, and last-used metadata; compare digests in constant time. Accept keys only in an `X-API-Key` header, redact the header from logs, and enforce per-key plus per-IP rate limits. Support multiple active keys per owner for rotation and immediate revocation. Initially allow only explicitly approved, non-sensitive read scopes such as public catalog/categories; do not grant admin, personal, order, payment, or mutation scopes by default. Enforce endpoint authorization and RLS independently of key validity.

This recommendation is the basis for [ADR-024: API Key Authentication](../../Architecture/ADR/ADR-024-Api-Key-Authentication).

## Decision
**Accepted.** See ADR-024.

## Date
2026-11-18

## References
- [ADR-024: API Key Authentication](../../Architecture/ADR/ADR-024-Api-Key-Authentication)
- [ADR-012: Auth Session (HttpOnly Cookies)](../../Architecture/ADR/ADR-012-Auth-Session-HttpOnly)
- [API Design](../../Architecture/API-Design)
- [Security](../../Architecture/Security)
