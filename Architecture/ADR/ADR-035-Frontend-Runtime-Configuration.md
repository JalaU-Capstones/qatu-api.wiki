---
title: ADR-035-Frontend-Runtime-Configuration
---
# ADR-035: Frontend Runtime Configuration

## Status
Proposed

## Date
2026-12-02

## Context
SP-32 investigated how to provide environment-specific Supabase URL, anon key, and API URL values to the static Vite frontend without baking them into the public Docker image. Dev and production use separate Supabase projects, so one immutable image cannot contain Dev URLs if it will later be promoted to production. SP-32 also requires safe serialization and explicit validation of runtime values.

## Decision
Adopt **Runtime Configuration Injection (Option B from SP-32)**:

1. **Configuration source:** The frontend will read configuration from `window.APP_CONFIG` when available.
2. **Build versus runtime:** Local development may use `import.meta.env.VITE_*` as a fallback. Production builds must not contain environment-specific values; leave production `VITE_*` build variables empty and give runtime configuration supplied at container startup precedence.
3. **Nginx entrypoint:** Extend the `nginx:alpine` image with a startup script that generates `/usr/share/nginx/html/config.js` from the container environment (`API_BASE_URL`, `SUPABASE_URL`, and `SUPABASE_ANON_KEY`). Serialize values as valid JSON rather than inserting raw shell values into executable JavaScript. The generated file will set `window.APP_CONFIG` with the API base URL, Supabase URL, and Supabase anon key. Fail startup explicitly if required configuration is missing.
4. **Load order and caching:** Load `/config.js` before the application module. Configure Nginx to serve it with `Cache-Control: no-store` so clients do not retain configuration from another deployment.
5. **Security:** Only browser-public values, including the Supabase anon key, may be passed to the client container. Never expose the Supabase service-role key or any other privileged credential to the frontend.

## Consequences

### Positive
- Enables “Build once, deploy anywhere”: the exact image tested in Dev can be promoted to production with production-specific runtime values.
- Keeps environment-specific configuration in deployment management rather than CI build arguments.
- Prevents stale `config.js` caching and fails visibly when required production configuration is missing.

### Negative
- Adds a startup script and runtime configuration file to the client container.
- Developers must distinguish the local `import.meta.env` fallback from production runtime configuration.
- Changes to the config-generation or Nginx caching behavior require container-level verification.

## Alternatives Considered

**Option A — Build separately for each environment.**
Rejected because environment-specific values would be embedded in the public bundle, and production would use a rebuild instead of the exact image tested in Dev.

**Option C — Proxy only the API URL and keep Supabase values at build time.**
Rejected because Dev and production use separate Supabase projects and a single immutable image needs both environments’ values at runtime.

## References
- [SP-32: Frontend Build-Time Configuration](../../Methodology/Spikes-and-PoC/SP-32-Frontend-Build-Time-Configuration)
- [ADR-026: Environment Variable Management](ADR-026-Environment-Variable-Management)
- [GitLab Issue #16](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/issues/16)
