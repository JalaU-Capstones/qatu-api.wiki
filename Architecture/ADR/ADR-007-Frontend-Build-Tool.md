---
title: ADR-007-Frontend-Build-Tool
---
# ADR-007: Frontend Build Tool

## Status
Accepted

## Date
2026-10-03

## Context
The Qatu Marketplace frontend uses HTML, CSS, and Vanilla JavaScript without frameworks. The project requires a build tool that supports bundling, minification, a development server, and hot module replacement (HMR) for an efficient development workflow. The team has basic JavaScript knowledge but limited experience with build tools in a production context. A spike (SP-07) was conducted to evaluate Vite, esbuild (standalone), Webpack 5, and Parcel against criteria including development server speed, HMR speed, configuration complexity, production build quality, ecosystem maturity, and alignment with Vanilla JavaScript.

## Decision
The team adopts Vite as the frontend build tool for Qatu Marketplace.

The frontend project structure will include:
- `vite.config.js` for Vite configuration
- `src/` for source files (HTML, CSS, JavaScript)
- `public/` for static assets
- `dist/` for production build output (generated)

Vite will be configured with:
- The official Vanilla JavaScript template
- ESLint and Prettier integration via plugins or pre-commit hooks
- Proxy configuration for API calls during development (to avoid CORS issues)
- Production build target ES2022

## Consequences

### Positive
- Instant development server startup using native ES modules eliminates the bundling step during development.
- Near-instant HMR (<50ms) enables rapid iteration on the Vanilla JavaScript frontend.
- First-class Vanilla JavaScript support with official templates requires zero framework-specific configuration.
- Production builds use Rollup (transitioning to Rolldown), providing excellent tree-shaking, code splitting, and asset optimization.
- Minimal configuration overhead reduces the risk of tooling errors and allows the team to focus on features.
- Vite has approximately 25 million weekly downloads and is the default choice for new projects in 2026, ensuring long-term community support.
- The team can learn Vite quickly without a significant ramp-up period.

### Negative
- The team must learn Vite's configuration API and plugin ecosystem, though this is minimal for Vanilla JavaScript projects.
- Vite's development server serves native ES modules, which means the development environment differs slightly from the production bundle. This is a known trade-off that Vite manages transparently.
- Some older browsers may not support native ES modules during development, but this does not affect production builds (which are bundled).

### Neutral
- Vite uses esbuild under the hood for dependency pre-bundling, leveraging esbuild's speed without requiring the team to configure it directly.
- The build tool choice does not affect the frontend architecture (MVVM) or the language (Vanilla JavaScript).
- Vite integrates with GitLab CI for automated builds and deployments.

## Alternatives Considered
- **esbuild (standalone):** Extremely fast as a bundler but lacks a built-in dev server and HMR. Better suited as a transformer within another tool (which Vite already uses). Not chosen as the primary frontend build tool.
- **Webpack 5:** Feature-rich and mature, but slow dev server startup, high configuration complexity (200+ lines for typical configs), and rarely chosen for new projects in 2026. Not chosen due to the project's short timeline and weekly sprints.
- **Parcel:** Zero-config and fast, but less commonly chosen for new projects and has a smaller ecosystem. Not chosen.
- **No build tool (native ES modules with a simple static server):** Would avoid tooling complexity entirely, but would lack minification, bundling, and optimized production builds. Not suitable for a production application.

## References
- Spike SP-07: Frontend Build Tool
- Vite documentation: https://vite.dev
- Vite official Vanilla template: https://vite.new/vanilla
- The State of JavaScript Build Tools in 2026 (PkgPulse)
- Webpack vs Vite vs esbuild: The 2026 Build Tool Comparison (DEV Community)