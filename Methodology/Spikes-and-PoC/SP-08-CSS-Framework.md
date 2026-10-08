---
title: SP-08-CSS-Framework
---
# Spike SP-08: CSS Framework

## Objective
Determine which CSS framework the Qatu Marketplace frontend should use, based on the project constraints (Vanilla JavaScript, Vite, MVVM, no React/Vue/Angular), team experience, and alignment with the responsive design requirements.

## Timebox
Start: 2026-10-08 10:00
End: 2026-10-08 11:00
Duration: 60 minutes

## Participants
- Agustin Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Options Considered
1. Bulma CSS
2. Tailwind CSS
3. Bootstrap 5
4. Plain CSS (custom, no framework)

## Investigation
The project requires a CSS framework for a Single Page Application built with Vanilla JavaScript and Vite, following MVVM. The framework must be responsive, easy to learn, and compatible with a pure JavaScript environment without framework-specific dependencies (no React, Vue, etc.). The team has a stated preference for Bulma CSS.

The following criteria were used for comparison:

- Alignment with Vanilla JavaScript and Vite
- Learning curve and team familiarity
- Responsive design capabilities
- Component availability (navbars, cards, forms, modals, etc.)
- Customization and theming (Sass variables, CSS variables, dark mode)
- Bundle size and performance
- JavaScript dependency (none required vs. required)
- Community support and maintenance status (2026)
- Accessibility
- Integration complexity with Vite

## Findings

### Comparison Matrix

| Criterion | Bulma CSS | Tailwind CSS | Bootstrap 5 | Plain CSS |
|-----------|-----------|--------------|-------------|-----------|
| **Approach** | Component-based, semantic class names | Utility-first, low-level classes | Component-based + utility classes | Custom, no predefined system |
| **JavaScript** | None (CSS only) | None (CSS only) | Includes JS components (modals, dropdowns) | None |
| **Vanilla JS alignment** | Excellent (pure CSS, no conflicts) | Excellent (pure CSS) | Good, but JS components are jQuery-era and not needed | Excellent |
| **Learning curve** | Low (intuitive class names) | Moderate (many utility classes) | Low (well-documented) | High (build from scratch) |
| **Responsive** | Yes (5 breakpoints, Flexbox grid) | Yes (responsive utilities) | Yes (12-column grid) | Manual |
| **Components** | Navbar, card, form, modal (CSS only), tabs, etc. | None (build from utilities) | Extensive (with JS behavior) | None |
| **Customization** | Sass variables, CSS variables (v1.0+) | Configuration file, extensive | Sass variables | Full control |
| **Dark mode** | Native (v1.0+ via CSS variables) | Yes (manual configuration) | Yes (v5.3+) | Manual |
| **Bundle size (full)** | ~65 KB (full build) | ~6-12 KB (generated, purged) | ~23 KB CSS + 16 KB JS | Custom, depends |
| **Bundle size (optimized)** | ~16 KB gzipped (moderate) | ~10 KB gzipped | ~23 KB CSS | Minimal |
| **Maintenance (2026)** | Active (v1.0.4, community sustained) | Very active | Very active | N/A |
| **Community (GitHub stars)** | ~50K | ~97K | ~174K | N/A |
| **Accessibility** | Good (some WCAG support) | Requires manual attention | Strong (WCAG 2.0) | Manual |
| **Vite integration** | Simple (`pnpm install bulma`, import in `main.js`) | Requires PostCSS configuration | Simple (`pnpm install bootstrap`, import CSS) | N/A |

### Key Observations

**Bulma CSS:**
- Pure CSS framework with no JavaScript. This is a perfect fit for the Vanilla JavaScript requirement, as there are no conflicting JS components or dependencies.
- Based on Flexbox and CSS Grid, with a simple and intuitive class naming convention (e.g., `is-primary`, `has-text-centered`).
- Sass-powered, allowing deep customization via variables. Bulma v1.0+ also supports CSS variables, enabling runtime theming and dark mode.
- Includes a comprehensive set of components: navbar, card, form controls, modal (CSS only), tabs, pagination, and more.
- Maintenance is active, with v1.0.4 released in April 2025 and repository activity continuing through September 2026. The community is described as "sustainable" and the v1.0 rewrite signaled active maintenance. Bulma is used by over 100,000 developers.
- Bundle size is moderate (~65 KB full build, ~16 KB gzipped). While larger than purged Tailwind, it is acceptable for a capstone project. Sass imports can be used to include only the needed components.
- Accessibility is reasonable but not as strong as Bootstrap. The team must be mindful of ARIA attributes and keyboard navigation when using CSS-only components.

**Tailwind CSS:**
- Utility-first framework that generates only the classes used, resulting in very small production bundles (~6-12 KB).
- Requires PostCSS configuration with Vite, adding a build step dependency.
- Excellent for custom designs, but the team has no prior experience and the utility class approach increases HTML verbosity.
- No pre-built components, which means the team must build everything from scratch (navbars, cards, modals).
- Very active community and ecosystem.

**Bootstrap 5:**
- The most popular CSS framework (74.8% market share among CSS frameworks).
- Includes JavaScript components (modals, dropdowns, tooltips) that require Bootstrap's JS bundle or custom implementation. This is unnecessary for a Vanilla JS project and could conflict with MVVM.
- Strong accessibility and comprehensive documentation.
- Larger bundle size due to the included JavaScript.
- The JS components are jQuery-era and not aligned with modern Vanilla JS practices.

**Plain CSS:**
- Full control, minimal bundle size.
- High development effort, especially for a 7-sprint project.
- No predefined components or responsive grid, requiring the team to build everything.
- Not recommended for a project with a short timeline.

### Recommendation
**Bulma CSS is recommended** as the CSS framework for Qatu Marketplace. This recommendation is based on the following:

1. **Perfect Vanilla JS alignment:** Bulma is pure CSS with no JavaScript. It integrates seamlessly with Vanilla JavaScript, Vite, and MVVM without conflicts or additional dependencies.
2. **Team preference and familiarity:** The team has a stated preference for Bulma, reducing the learning curve and enabling faster development.
3. **Component availability:** Bulma provides all the components needed for the marketplace (navbar, card, form, modal, tabs, pagination) as pure CSS, which the team can control with their own JavaScript.
4. **Customization and theming:** Bulma v1.0+ supports CSS variables and Sass, enabling runtime theming, dark mode, and color palette customization.
5. **Active maintenance:** Bulma is actively maintained, with v1.0.4 and ongoing repository activity through 2026.
6. **Responsive design:** Bulma includes a Flexbox-based grid system and 5 responsive breakpoints, sufficient for the responsive design requirements (EP-11).

**Alternatives considered:**
- **Tailwind CSS:** Excellent for custom designs and smaller bundles, but requires PostCSS configuration, has a steeper learning curve, and lacks pre-built components. Not chosen for this project.
- **Bootstrap 5:** The most popular framework, but its JavaScript components are unnecessary for a Vanilla JS project and add bundle weight. Not chosen.
- **Plain CSS:** Full control but too much effort for the project timeline. Not chosen.

This recommendation is preliminary and must be confirmed by the team during the spike session.

## Decision
Accepted. The team agrees to use Bulma CSS as the CSS framework for Qatu Marketplace.

## Date
2026-10-08

## References
- ADR-008: CSS Framework
- Bulma official documentation: https://bulma.io
- Bulma GitHub repository: https://github.com/jgthms/bulma
- Colorlib: Best HTML & CSS Frameworks 2026
- QuartzDevs: Best CSS Frameworks 2026
- npm-compare: bootstrap vs bulma vs tailwindcss
- CanvaTemplate: Bootstrap 5 vs Bulma vs Foundation (2026)
- Snyk: Bulma package maintenance status
- Architecture/Frontend