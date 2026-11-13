---
title: ADR-019-Image-Delivery-URL-Strategy
---
# ADR-019: Image Delivery URL Strategy

## Status
Accepted

## Date
2026-11-13

## Context

Qatu Marketplace stores user avatars and product images in Supabase Storage (ADR-010). Today the API returns URLs pointing directly at the Supabase Storage host:
- Dev: `http://localhost:54321/storage/v1/object/public/avatars/{user_id}/avatar.webp`
- Prod: `https://<project>.supabase.co/storage/v1/object/public/product-images/{product_id}/primary.webp`

Three problems:
1. **Leaky URL.** Supabase's hostname and path structure are visible to end users, complicating future CDN offload or storage migration.
2. **Dev friction.** The browser must reach `localhost:54321` (Supabase CLI port), requiring CORS configuration on Supabase Storage and a separate origin from the SPA.
3. **Environment inconsistency.** The URL differs between dev and prod by design, so cached URLs cannot be compared across environments during triage.

The user requested that image URLs be served from the SPA origin: `https://qatu.com/avatars/{...}` and `https://qatu.com/product-images/{...}`.

## Decision

**Adopt client-side reverse proxy (Option A) with a phased rollout gated by the `PUBLIC_APP_URL` environment variable.**

### Phase 1 — Backend mechanism (in scope for US-16 backend branch)
- Add `PUBLIC_APP_URL` to `api/.env.example`. Default value: **empty**.
- `SupabaseStorageService.getPublicUrl(bucket, path)`:
  - If `PUBLIC_APP_URL` is empty/unset → return the current Supabase URL (behavior unchanged).
  - If `PUBLIC_APP_URL` is set → return `{PUBLIC_APP_URL}/{bucket}/{path}`.
- Add unit tests covering both branches.
- **No URL returned to the frontend changes until Phase 2.**

### Phase 2 — Frontend proxy (deferred to US-16 frontend branch)
- `client/nginx/default.conf` gains two proxy blocks:
  - `location /avatars/ { proxy_pass https://<supabase-host>/storage/v1/object/public/avatars/; }`
  - `location /product-images/ { proxy_pass https://<supabase-host>/storage/v1/object/public/product-images/; }`
- `PUBLIC_APP_URL` is set to `http://localhost:5173` (dev) or `https://qatu.com` (prod).
- URLs migrate atomically.

### Phase 3 — CDN offload (future, out of scope)
- Optional Cloudflare / CloudFront / Bunny domain can front Phase 2 without changing the API. URL pattern is unaffected.

### Fallback behavior

If Phase 2 is delayed, Phase 1's empty `PUBLIC_APP_URL` ensures nothing breaks:
- The frontend continues to receive Supabase URLs.
- Existing stored image paths remain valid.
- No database migration needed — only path strings are stored (per ADR-010); URLs are computed on read.

## Consequences

### Positive
- **URL vendor-neutrality.** After Phase 2, the SPA origin is the only origin users see.
- **Dev parity.** Frontend origin serves images in dev — no CORS, no `:54321` in browser devtools.
- **Phased, reversible.** Phase 1 ships today with zero behavior change. Phase 2 flips in one env var. Phase 3 is additive.
- **No database migration.** Paths stay in DB; URL is derived at read time.
- **No client SDK change.** The frontend already receives URL strings; only the string content changes.

### Negative
- **Frontend dependency.** Phase 2 requires a `client` repo change. Until it lands, `PUBLIC_APP_URL` must stay empty.
- **One nginx hop per image.** ~1 ms latency per request. Acceptable for capstone scale.
- **Two config surfaces to keep in sync.** `PUBLIC_APP_URL` (backend env) and `client/nginx/default.conf` (proxy targets) must reference the same Supabase host. Mitigation: `CONTAINERIZATION.md` documents both.

### Neutral
- The actual bytes still come from Supabase Storage. Intentional — the goal is URL neutrality, not storage replacement.
- Signed URLs (if used for private content later) need the proxy to forward query strings, or the API to generate signed URLs. Documented as future work.

## Alternatives Considered

| Alternative | Why rejected |
|-------------|--------------|
| **API proxy endpoint** (`GET /v1/images/{bucket}/{path}`) | Adds API load and latency; mixes static asset serving with REST endpoints; the API is rate-limited and not designed for byte streaming. |
| **External CDN** (Cloudflare/CloudFront) | Cannot reproduce in local dev; adds an external dependency for capstone evaluation; hides Supabase but adds a new vendor. |
| **Direct Supabase URL with CORS whitelist** (status quo) | The user explicitly requested SPA-origin URLs. Leaves Supabase hostname in public URLs. |
| **Presigned URLs everywhere** | Adds crypto overhead per request; URLs expire; incompatible with browser caching; overkill for public buckets. |
| **Migrate off Supabase Storage** | Out of scope; the storage backend works; the URL is the only issue. |

## Future Work

- **Signed URLs via the proxy:** If private buckets are added later, the proxy must forward query strings (default `proxy_pass` behavior) or the API must generate signed URLs. Deferred.
- **CDN offload:** Phase 3. Pre-wired by the `{PUBLIC_APP_URL}/{bucket}/{path}` pattern.
- **Cache-Control tuning:** Phase 2 should add `expires` / `Cache-Control` headers to reduce load. Deferred to frontend implementation.
- **Migration to a non-Supabase backend:** The URL pattern is storage-agnostic. If storage migrates (S3, R2), only the proxy target changes.

## References
- [SP-18: Image Delivery URL Strategy](../../Methodology/Spikes-and-PoC/SP-18-Image-Delivery-URL-Strategy)
- [ADR-010: Image Storage](ADR-010-Image-Storage)
- [ADR-016: Containerization](ADR-016-Containerization)
- [ADR-018: DevOps Topology](ADR-018-DevOps-Topology)
- [API-Design](../API-Design)
- [Architecture/DevOps](../DevOps)
