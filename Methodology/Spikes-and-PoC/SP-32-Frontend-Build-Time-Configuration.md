---
title: SP-32-Frontend-Build-Time-Configuration
---
# Spike SP-32: Frontend Build-Time Configuration & Security

## Objective
Determine how to provide the Supabase URL, Supabase anon key, and API URL to the Vanilla JS/Vite frontend without baking environment-specific configuration into a public Docker image.

## Timebox
- Duration: 2 hours
- Date: 2026-12-02

## Participants
- Not recorded (documentation and code review).

## Context
The Qatu client is a static Single Page Application built with Vite. Vite replaces `import.meta.env.VITE_*` references at build time, so values supplied during the image build become part of the static bundle. GHCR images are public and the production Supabase project is separate from dev; consequently, one image cannot safely contain environment-specific Supabase configuration if it is to be promoted unchanged between environments.

The current client Dockerfile declares `VITE_API_BASE_URL`, `VITE_SUPABASE_URL`, and `VITE_SUPABASE_ANON_KEY` as build arguments and uses them during `pnpm build`. The API client and product image URL utility read `import.meta.env` directly. The runtime Nginx image serves the generated `dist/` files, runs as the `nginx` user, and has no application configuration entrypoint. The Nginx configuration currently gives JavaScript assets long-lived immutable caching. There is no existing `window.APP_CONFIG` or generated runtime `config.js`.

## Options Considered

### Option A — Build per environment (Status Quo)
Build separate Docker images for dev and prod, baking `VITE_SUPABASE_URL` and related values at build time.
- **Pros:** No runtime configuration complexity.
- **Cons:** Violates “Build once, deploy anywhere.” Production requires a rebuild, so it may differ from the image tested in dev. Public build-time values are visible in the image and browser bundle.

### Option B — Runtime Configuration Injection (`config.js`) (Recommended)
Keep environment-specific `VITE_*` values out of the production build. Generate a `config.js` file at container startup, using an entrypoint or Nginx template, that assigns the public runtime values to `window.APP_CONFIG`.
- **Pros:** The same LTS image can be tested in dev and deployed to prod with environment-specific values supplied at runtime.
- **Cons:** The frontend must read runtime configuration instead of relying exclusively on `import.meta.env`; Nginx startup and caching behavior must be updated and tested.

### Option C — Nginx Reverse Proxy for Backend URL, Build-time for Supabase
Make only the API URL dynamic and keep Supabase configuration at build time.
- **Pros:** Keeps the API URL setup simple.
- **Cons:** Dev and prod use separate Supabase projects, so a single immutable image cannot have the correct Supabase URL for both environments.

## Investigation

### Findings
1. **Current configuration is build-time.** The client Dockerfile passes `VITE_*` values into the Vite build. `src/models/api/client.js` reads the Supabase URL, anon key, and API base URL from `import.meta.env`; `src/utils/productImageUrl.js` independently reads the API base URL. A runtime configuration change should centralize these reads so API calls, Supabase initialization, and image URL construction use one configuration source.
2. **The runtime image can generate configuration as an unprivileged user.** The Dockerfile copies `dist/` with ownership assigned to `nginx` and runs the Nginx image as that user. A startup entrypoint can write only the generated configuration file before starting Nginx; it should not require running the web server as root.
3. **Load configuration before application modules.** `index.html` currently loads `/src/main.js` as a module. The runtime config script must be loaded before the application bundle so `window.APP_CONFIG` is available when modules initialize.
4. **Avoid stale runtime configuration.** The Nginx static asset rule currently applies long-lived immutable caching to `.js` files. Add an exact `/config.js` route or equivalent response header with `Cache-Control: no-store` (or an equally safe non-stale policy), so a container restart does not leave clients using another environment's configuration.
5. **Treat injected values as public.** `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `API_BASE_URL` are browser-visible configuration, not secrets. Supabase authorization must rely on Row Level Security and appropriate policies. Never inject a Supabase service-role key, JWT signing secret, or other privileged credential into the client image or `config.js`.
6. **Serialize safely.** The entrypoint must encode values as valid JSON/JavaScript data and validate required variables; raw shell substitution into executable JavaScript is unsafe. Fail startup with an explicit error if required production configuration is missing rather than serving an incorrectly configured SPA.
7. **Keep a development fallback only.** `window.APP_CONFIG` should take precedence. `import.meta.env` can remain a local Vite development fallback, but production builds must not contain environment-specific values that silently override or mask missing runtime configuration.

## Recommendation
Adopt **Option B (Runtime Configuration Injection)**:

1. Read `window.APP_CONFIG` first through a shared configuration helper used by the API client, Supabase client, and product image URL utility. Retain `import.meta.env` only as a local-development fallback.
2. Generate `config.js` from container environment variables at startup, before Nginx serves the SPA. Include `API_BASE_URL`, `SUPABASE_URL`, and `SUPABASE_ANON_KEY`; use safe serialization and explicit required-value validation.
3. Load `/config.js` before the application module in `index.html`. Ensure Nginx does not cache it as an immutable static asset.
4. Have Ansible provide the environment-specific public values to the client container. Keep dev and production values separate, and never provide privileged Supabase credentials to the frontend.
5. Verify the same image digest can be deployed with distinct dev and production runtime configuration, and test that a missing or malformed production configuration fails visibly.

## Decision
Pending formal ADR. This spike recommends Option B; no frontend code or container configuration was changed as part of this research phase.

## Date
2026-12-02

## References
- [ADR-026: Environment Variable Management](../../Architecture/ADR/ADR-026-Environment-Variable-Management)
- [ADR-032: Dual-CI Architecture](../../Architecture/ADR/ADR-032-Dual-CI-Architecture)
- [ADR-033: CD Pipeline and LTS Tagging](../../Architecture/ADR/ADR-033-CD-Pipeline-And-LTS-Tagging)
- Implementation evidence reviewed in qatu-client: `Dockerfile`, `vite.config.js`, `index.html`, `nginx/default.conf`, `src/models/api/client.js`, `src/utils/productImageUrl.js`, and `docker-compose.prod.yml`.
