---
title: SP-18-Image-Delivery-URL-Strategy
---
# Spike SP-18: Image Delivery URL Strategy

## Objective
Decide how the API returns image URLs (avatars, product images) to the frontend, so that:
1. The URL origin is stable across environments (dev, staging, prod) without leaking Supabase internals.
2. The URL does not depend on a public CDN domain for local development.
3. Existing Supabase-stored images remain usable without migration.
4. The solution ships in two phases: backend now (mechanism + toggle), frontend proxy later (nginx rewrite).

## Timebox
- Date: 2026-11-13
- Scope: Architectural decision + documented plan. Backend mechanism is partially in scope; frontend proxy is fully deferred.

## Participants
- Alejandro Botina (@CodeWithBotinaOficial)
- Agustín Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)

## Context
Currently the API returns image URLs pointing directly to Supabase Storage:
- `http://localhost:54321/storage/v1/object/public/avatars/{user_id}/avatar.webp` (dev)
- `https://<project>.supabase.co/storage/v1/object/public/product-images/{product_id}/primary.webp` (prod)

This leaks Supabase's hostname and path structure. When the frontend renders these URLs:
- In dev, the browser must reach `localhost:54321` (Supabase CLI port) — this requires CORS configuration on the Supabase Storage side.
- In prod, the URL hardcodes the Supabase project domain, preventing CDN offload, domain rotation, or migration to a different storage backend.
- Target: `https://qatu.com/avatars/{...}` or `https://qatu.com/product-images/{...}` served through the SPA origin.

## Options Considered

### Option A — Client nginx reverse proxy (`{PUBLIC_APP_URL}/{bucket}/{path}`)
- Client nginx (already present at `client/nginx/default.conf`) adds two proxy blocks:
  - `location /avatars/ { proxy_pass https://<supabase-host>/storage/v1/object/public/avatars/; }`
  - `location /product-images/ { proxy_pass https://<supabase-host>/storage/v1/object/public/product-images/; }`
- API returns `{PUBLIC_APP_URL}/{bucket}/{path}` — e.g. `http://localhost:5173/avatars/{user_id}/avatar.webp` in dev, `https://qatu.com/avatars/...` in prod.
- **Pros:** Same-origin as the SPA; no CORS; no client SDK change; hides Supabase hostname; works locally without DNS setup.
- **Cons:** Requires touching the `client` repo (deferred to frontend implementation); adds one nginx hop.

### Option B — API proxy endpoint (`GET /v1/images/{bucket}/{path}` → 302)
- New endpoint on the API side; returns 302 to a signed Supabase URL (or streams the bytes).
- **Pros:** Pure backend; no client changes; the URL pattern is under `/v1`.
- **Cons:** Every image hits the API (load + latency + rate limiting); adds a hop; the URL prefix `/v1/images/...` mixes static asset serving with REST endpoints.

### Option C — External CDN (Cloudflare / CloudFront / Bunny)
- Configure a custom domain (`cdn.qatu.com`) to front Supabase Storage.
- **Pros:** Scalable; hides Supabase; cacheable.
- **Cons:** Requires DNS + CDN account; does not work in local dev (no DNS); adds an external dependency for capstone evaluation.

## Investigation

### Findings

1. **Dev environment parity:** Option C is impossible to reproduce in local dev. Options A and B both work in dev.
2. **Load:** Option A adds one nginx proxy hop per image. Option B adds an API hop (worse — the API is rate-limited and not designed to serve static assets).
3. **Decoupling:** Option A couples image delivery to the SPA origin. When the frontend later migrates to a different origin, image URLs migrate with it — the desired behavior for a vendor-neutral URL scheme.
4. **Supabase dependency:** All three options still depend on Supabase Storage for the actual bytes. The goal is to hide that from the URL, not to replace it.

### Adjacent problems

Related problems documented here so they are not lost:

- **P-OAuth-Avatar:** OAuth-authenticated users cannot upload an avatar today. Symptom reported; root cause not yet diagnosed. Hypotheses (to be validated in backend infra work):
  - `SupabaseStorageService` may use the user's JWT instead of the `SERVICE_ROLE_KEY`.
  - `avatar_path` may be derived from `user.email` (not always present in OAuth JWTs) instead of `user.sub`.
  - The `avatars` bucket RLS policy may reference `auth.uid()` in a way that fails when `sub` and `email` diverge.
  - The frontend `multipart/form-data` request may fail CSRF validation from a different origin in the OAuth callback flow.
  - Resolution deferred to backend infra work. Fix will be documented in `api/.docs/SUPABASE-STORAGE-SETUP.md`.

- **P-Product-Images-Bucket:** The `product-images` Supabase bucket and its RLS policies do not yet exist. Needed before US-16 image upload can be tested end-to-end.
  - Resolution deferred to backend infra work. Mirror the `avatars` setup (`supabase/config.toml` section + `supabase/migrations/..._product-images_bucket_policies.sql`).

- **P-Test-Seller-Seed:** The `seed-sample-products` Sequelize seeder creates products for a seller UUID (`...0002`) and email (`seller@example.qatu.pe`) with no login credentials. A Supabase seed (`supabase/seed.sql`) is needed to create the same user with a documented password.
  - Resolution deferred to backend infra work. Password documented in `api/.docs/TEST-SELLER-SETUP.md`.

## Recommendation

**Adopt Option A with a phased rollout gate controlled by a single environment variable:**

- **Phase 1 (backend, in scope for US-16 backend branch):** Add the mechanism. `SupabaseStorageService.getPublicUrl(bucket, path)` reads `PUBLIC_APP_URL`. If empty/unset, return the current Supabase URL. If set, return `{PUBLIC_APP_URL}/{bucket}/{path}`. Default value in `.env.example`: empty.
- **Phase 2 (frontend, deferred to US-16 frontend branch):** Add nginx proxy blocks in `client/nginx/default.conf`. Set `PUBLIC_APP_URL=http://localhost:5173` (dev) or `https://qatu.com` (prod). URLs migrate atomically.
- **Phase 3 (future, out of scope):** Option C can layer on top without changing the API.

Three properties the alternatives lack:
1. **Ships safely today** — with `PUBLIC_APP_URL` empty, behavior is identical to current.
2. **Flips in one env change** — no code change when frontend proxy lands.
3. **No vendor lock-in** — Option C can layer on top later.

## Decision
**Accepted.** See ADR-019.

## Date
2026-11-13

## References
- [ADR-019: Image Delivery URL Strategy](../../Architecture/ADR/ADR-019-Image-Delivery-URL-Strategy)
- [ADR-010: Image Storage](../../Architecture/ADR/ADR-010-Image-Storage)
- [ADR-016: Containerization](../../Architecture/ADR/ADR-016-Containerization)
- [ADR-018: DevOps Topology](../../Architecture/ADR/ADR-018-DevOps-Topology)
- [API-Design](../../Architecture/API-Design)
- [SP-10: Image Storage](SP-10-Image-Storage)
