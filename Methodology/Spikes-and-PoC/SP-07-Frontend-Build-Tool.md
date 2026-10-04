---
title: SP-07-Frontend-Build-Tool
---
# Spike SP-07: Frontend Build Tool

## Objective
Determine which build tool the Qatu Marketplace frontend should use for bundling, minification, development server, and hot module replacement, based on the confirmed frontend stack (HTML, CSS, Vanilla JavaScript) and the team's experience level.

## Timebox
Start: 2026-10-03 23:50  
End: 2026-10-04 00:15  
Duration: 25 minutes  

## Participants
- Agustin Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Options Considered
1. Vite
2. esbuild (standalone)
3. Webpack 5
4. Parcel
5. No build tool (native ES modules with a simple static server)

## Investigation
The project requires a build tool for the frontend, which uses HTML, CSS, and Vanilla JavaScript without frameworks. The build tool must support bundling, minification, a development server, and hot module replacement (HMR) for an efficient development workflow. The team has basic JavaScript knowledge but limited experience with build tools in a production context.

The following criteria were used for comparison:

- Development server startup speed
- Hot module replacement (HMR) speed
- Configuration complexity
- Ecosystem and plugin availability
- Alignment with Vanilla JavaScript (no framework)
- Production build quality (minification, tree-shaking, code splitting)
- Learning curve for a team with basic build tool experience
- CI/CD integration with GitLab

## Findings

### Development Experience

| Criterion | Vite | esbuild (standalone) | Webpack 5 | Parcel |
|-----------|------|----------------------|-----------|--------|
| Dev server startup | Instant (native ESM, no bundling during dev) | No built-in dev server; requires custom setup | Slow (bundles entire app before serving) | Fast (zero-config) |
| HMR speed | Near-instant (<50ms) | N/A (not a dev server) | Slow on large apps (~400ms for medium apps) | Good |
| Configuration complexity | Low (sensible defaults, minimal config) | Very low for CLI usage; no dev server | High (200+ lines for typical config) | Zero-config |
| Learning curve | Low | Low (for CLI usage) | Moderate to high | Low |

Sources: Vite leverages native ES modules during development, eliminating the need to bundle the entire application before serving. The dev server starts in milliseconds, and HMR updates are near-instant regardless of project size. Webpack, by contrast, must bundle the entire application before it can serve the dev server, leading to startup times of seconds to minutes for medium-sized applications[reference:0]. esbuild is extremely fast but lacks a built-in dev server and HMR; it is primarily a bundler and transpiler[reference:1]. Parcel offers zero-config setup but is less commonly chosen for new projects in 2026.

### Production Build Quality

| Criterion | Vite | esbuild (standalone) | Webpack 5 | Parcel |
|-----------|------|----------------------|-----------|--------|
| Production bundler | Rollup (or Rolldown in Vite 6+) | esbuild | Webpack | Parcel |
| Minification | Yes | Yes | Yes | Yes |
| Tree-shaking | Excellent (Rollup-based) | Good | Excellent | Good |
| Code splitting | Good | Basic | Excellent | Good |
| CSS handling | Built-in support | Limited (no CSS modules) | Excellent (with loaders) | Built-in |
| Asset optimization | Yes | Basic | Yes | Yes |

Sources: Vite uses Rollup for production builds, providing excellent tree-shaking and good code splitting. Vite 6+ is moving toward Rolldown, a Rust-based bundler with a Rollup-compatible API that is 10-30x faster than Rollup[reference:2]. esbuild's production bundling is fast but less flexible, with limited CSS handling and basic code splitting[reference:3]. Webpack remains the most feature-rich for complex production builds but with higher configuration overhead[reference:4].

### Ecosystem and Community (2026)

| Criterion | Vite | esbuild | Webpack 5 | Parcel |
|-----------|------|---------|-----------|--------|
| Weekly downloads (npm) | ~25M | ~20M | ~30M | Lower |
| GitHub stars | 72K+ | 38K+ | 65K+ | 43K+ |
| 2026 relevance | Default choice for new projects | Powers most other bundlers as transformer | Legacy dominant, rarely chosen for new projects | Niche |
| Vanilla JS support | First-class | First-class | Requires configuration | First-class |

Sources: Vite has approximately 25 million weekly downloads and is the default choice for new projects in 2026, including vanilla JavaScript projects[reference:5]. esbuild has approximately 20 million weekly downloads and powers most other bundlers as the underlying transformer, but is rarely deployed directly[reference:6]. Webpack has approximately 30 million weekly downloads but is rarely chosen for new projects; it remains dominant in legacy applications[reference:7].

### Vanilla JavaScript Alignment

Vite provides first-class support for Vanilla JavaScript projects out of the box. The `vanilla` and `vanilla-ts` templates are official Vite templates, and the tool requires no framework-specific configuration[reference:8]. Webpack requires manual configuration for Vanilla JavaScript, including setting up loaders for HTML, CSS, and JavaScript. esbuild supports Vanilla JavaScript natively but lacks a development server and HMR.

### CI/CD Integration

All three tools integrate with GitLab CI. Vite and Webpack both produce static assets that can be deployed to any static hosting service. esbuild can be used as part of a CI pipeline for building libraries or as a transformer, but its lack of a dev server makes it less suitable as the primary frontend build tool.

## Recommendation
Vite is recommended as the frontend build tool for Qatu Marketplace. This recommendation is based on the following:

1. **Instant development server:** Vite serves files as-is using native ES modules during development, eliminating the bundling step and providing near-instant startup. This is critical for weekly sprints where developer time is at a premium.

2. **Near-instant HMR:** Hot module replacement updates are pushed to the browser in under 50ms, regardless of project size. This enables rapid iteration on the Vanilla JavaScript frontend.

3. **First-class Vanilla JavaScript support:** Vite provides official `vanilla` and `vanilla-ts` templates, requiring zero framework-specific configuration. The team can start building immediately.

4. **Excellent production builds:** Vite uses Rollup (and is transitioning to Rolldown) for production, providing excellent tree-shaking, code splitting, and asset optimization. The output is optimized for performance, which aligns with the project's non-functional requirements.

5. **Low configuration overhead:** Vite requires minimal configuration for Vanilla JavaScript projects. This reduces the risk of configuration errors and allows the team to focus on features rather than tooling.

6. **Large and growing ecosystem:** Vite has approximately 25 million weekly downloads and 72K+ GitHub stars. It is the default choice for new projects in 2026, including vanilla JavaScript projects. The plugin ecosystem is rich and growing.

7. **Low learning curve:** The team has basic JavaScript knowledge. Vite's configuration is minimal, and its CLI is intuitive. The team can learn Vite quickly without a significant ramp-up period.

**Alternative considerations:**
- **esbuild standalone:** Extremely fast as a bundler, but lacks a built-in dev server and HMR. It is better suited as a transformer within another tool (which Vite already uses under the hood). Not recommended as the primary frontend build tool.
- **Webpack 5:** Feature-rich and mature, but slow dev server startup, high configuration complexity, and rarely chosen for new projects in 2026. Not recommended for a short project with weekly sprints.
- **Parcel:** Zero-config and fast, but less commonly chosen for new projects and has a smaller ecosystem. Not recommended.

## Decision
Accepted. The team agrees to use Vite as the frontend build tool for Qatu Marketplace.

## Date
2026-10-03

## References
- ADR-007: Frontend Build Tool
- Vite documentation: https://vite.dev
- Vite official Vanilla template: https://vite.new/vanilla
- esbuild documentation: https://esbuild.github.io
- Webpack documentation: https://webpack.js.org
- The State of JavaScript Build Tools in 2026 (PkgPulse)
- Webpack vs Vite vs esbuild: The 2026 Build Tool Comparison (DEV Community)