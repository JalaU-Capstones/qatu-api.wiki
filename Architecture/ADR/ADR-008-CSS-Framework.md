---
title: ADR-008-CSS-Framework
---
# ADR-008: CSS Framework

## Status
Accepted

## Date
2026-10-08

## Context
The Qatu Marketplace frontend is a Single Page Application built with HTML, CSS, and Vanilla JavaScript, using Vite as the build tool and following MVVM. The project requires a CSS framework that is responsive, easy to learn, and compatible with a pure JavaScript environment without framework-specific dependencies. The team has a stated preference for Bulma CSS. A spike (SP-08) was conducted to evaluate Bulma, Tailwind CSS, Bootstrap 5, and Plain CSS against criteria including Vanilla JS alignment, learning curve, component availability, customization, bundle size, JavaScript dependency, maintenance, and accessibility.

## Decision
The team adopts **Bulma CSS** as the CSS framework for Qatu Marketplace.

Bulma will be installed via pnpm and imported in the Vite entry point:

```bash
pnpm add bulma
```

```javascript
// src/main.js
import 'bulma/css/bulma.css';
```

For customization, the team will use Bulma's Sass variables and CSS variables. Dark mode will be implemented using Bulma's native dark theme.

## Consequences

### Positive
- Bulma is pure CSS with no JavaScript, perfect for a Vanilla JS project with MVVM.
- Intuitive, semantic class names (e.g., `is-primary`, `has-text-centered`) reduce the learning curve.
- Comprehensive component library: navbar, card, form, modal (CSS only), tabs, pagination, and more.
- Responsive design with 5 breakpoints and Flexbox grid system, satisfying EP-11.
- Sass-powered customization with CSS variables for runtime theming and dark mode.
- Active maintenance (v1.0.4, community sustained) and a healthy community.
- Simple Vite integration: install and import the CSS file.
- No conflicts with Vanilla JavaScript or MVVM, as there are no JS components to override.

### Negative
- Bundle size is moderate (~65 KB full build, ~16 KB gzipped). The team can use Sass imports to include only the needed components, reducing the final bundle.
- Accessibility is reasonable but requires manual attention (ARIA attributes, keyboard navigation). The team must be mindful when using CSS-only components like modals and dropdowns.
- Bulma v1.0 introduced breaking changes from v0.x. The team must follow v1.x documentation.
- Dark mode requires using the `data-theme` attribute and CSS variables.

### Neutral
- Bulma does not provide JavaScript behavior. The team must implement interactive components (modals, dropdowns, tabs) with Vanilla JavaScript. This is consistent with the Vanilla JS requirement and gives the team full control.
- The team's preference for Bulma reduces the need for extensive training and accelerates development.
- Bundle optimization will be revisited during EP-10 (Performance and Availability) if needed.

## Alternatives Considered
- **Tailwind CSS:** Utility-first, smaller bundles, but requires PostCSS configuration, has a steeper learning curve, and lacks pre-built components. Not chosen for this project.
- **Bootstrap 5:** Most popular framework, but includes JavaScript components that are unnecessary for a Vanilla JS project and add bundle weight. Not chosen.
- **Plain CSS:** Full control but too much effort for the project timeline. Not chosen.

## References
- Spike SP-08: CSS Framework
- Bulma official documentation: https://bulma.io
- Bulma GitHub repository: https://github.com/jgthms/bulma
- Bulma dark mode documentation: https://bulma.io/documentation/features/dark-mode/
- Architecture/Frontend
- ADR-006: Testing Framework
- ADR-007: Frontend Build Tool