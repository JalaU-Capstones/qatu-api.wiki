---
title: UI-Design-System
---
# UI Design System

## Status
Approved by the team on 2026-10-12.

## Purpose
This document defines the visual design system for the Qatu Marketplace frontend. It is the single source of truth for colors, typography, spacing, radius, motion, and component styling. The design tokens are authored in Figma and exported as DTCG-compliant JSON. This document maps the tokens to CSS custom properties used by Bulma and the Vanilla JavaScript frontend.

## Design Source

**Figma file:** [Q-atu Design System](https://www.figma.com/design/CdDUOKZHnmoPbvgxMolUNE/Q-atu?node-id=9-1370&m=dev&t=Ybulw0EgYe4IZW5j-1)

The Figma file contains:
- Design tokens (Mode 1)
- Mockups for all screens in `Artifacts/Design/Mockups-Guide`
- Component library
- Responsive variants (desktop, tablet, mobile)

**Access:** All team members have edit access. The Product Owner has view access.

## Design Principles

1. **Simplicity first.** The marketplace surfaces products; the UI must not compete with them.
2. **Consistency.** Every screen uses the same tokens, spacing rhythm, and component patterns.
3. **Accessibility.** Minimum contrast ratio of 4.5:1 for text and 3:1 for UI components. All interactive elements are keyboard-navigable.
4. **Responsive by default.** Every screen works on desktop (1920x1080), tablet (768x1024), and mobile (375x667).
5. **Performance.** Tokens are pure CSS variables. No runtime JavaScript is required to apply them.
6. **Dark mode ready.** The token system supports a dark theme via the `data-theme` attribute.

## Token File

The tokens are stored in the frontend repository at:
```
src/views/styles/tokens/tokens.json
```

The build process generates `src/views/styles/tokens/tokens.css` with CSS custom properties. This file is imported in `src/main.js` before Bulma, so overrides work correctly.

**Regeneration:** When tokens change in Figma, export the JSON, replace `tokens.json`, and run:
```bash
pnpm run tokens:build
```

## Color Palette

### Brand and Semantic Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `color.blue-600` | `#0090FF` | Primary action, links, focus |
| `color.blue-700` | `#0072F5` | Primary action hover |
| `color.blue-800` | `#0062D1` | Primary action active |
| `color.blue-1000` | `#EBF6FF` | Primary action background (light) |

### Status Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `color.green-600` | `#1A9338` | Success, published state, in-stock |
| `color.amber-600` | `#E79D13` | Warning, low stock, pending state |
| `color.red-600` | `#E5484D` | Error, out-of-stock, cancelled state |
| `color.blue-600` | `#0090FF` | Info, confirmed state, shipped state |

### Neutral Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `color.gray-1000` | `#EDEDED` | Light backgrounds, cards |
| `color.gray-900` | `#A1A1A1` | Muted text, placeholders |
| `color.gray-800` | `#7D7D7D` | Secondary text |
| `color.gray-700` | `#8F8F8F` | Disabled text |
| `color.gray-600` | `#878787` | Icons |
| `color.gray-500` | `#454545` | Borders (light mode) |
| `color.gray-400` | `#2E2E2E` | Elevated surfaces (dark mode) |
| `color.gray-300` | `#292929` | Card background (dark mode) |
| `color.gray-200` | `#1F1F1F` | Page background (dark mode) |
| `color.gray-100` | `#1A1A1A` | Deepest background (dark mode) |
| `color.background-100` | `#0A0A0A` | Base background (dark mode) |
| `color.background-200` | `#000000` | Absolute black (dark mode) |

### Foreground and Background

| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| `color.foreground` | `#000000` | `#FFFFFF` | Primary text |
| `color.background` | `#FFFFFF` | `#000000` | Page background |
| `color.selection` | `#EDEDED` | `#EDEDED` | Text selection highlight |
| `color.selection-text-color` | `#1A1A1A` | `#1A1A1A` | Text selection foreground |

### Alpha Colors

| Token | Value | Usage |
|-------|-------|-------|
| `color.gray-alpha-100` | `#FFFFFF` 6% | Subtle borders on dark |
| `color.gray-alpha-200` | `#FFFFFF` 9% | Divider lines |
| `color.gray-alpha-300` | `#FFFFFF` 13% | Disabled background |
| `color.gray-alpha-500` | `#FFFFFF` 24% | Muted overlays |
| `color.gray-alpha-1000` | `#FFFFFF` 92% | Strong overlay |

### Focus and Contrast

| Token | Hex | Usage |
|-------|-----|-------|
| `color.focus-color` | `#52A8FF` | Focus ring (2px outline) |
| `color.contrast-fg` | `#FFFFFF` | Text on colored backgrounds |

## Typography

### Font Family

| Token | Value | Fallback |
|-------|-------|----------|
| `font.sans` | `GeistSans` | `Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif` |
| `font.mono` | `Menlo` | `"SF Mono", Monaco, "Cascadia Code", monospace` |

The font is loaded via `@font-face` in `src/views/styles/main.css`. If the Geist font files are not available, the fallback Inter is used.

### Font Weights

| Token | Value | Name |
|-------|-------|------|
| `font.weight-thin` | 100 | Thin |
| `font.weight-extralight` | 200 | Extra Light |
| `font.weight-light` | 300 | Light |
| `font.weight-normal` | 400 | Regular |
| `font.weight-medium` | 500 | Medium |
| `font.weight-semibold` | 600 | Semi Bold |
| `font.weight-bold` | 700 | Bold |
| `font.weight-extrabold` | 800 | Extra Bold |
| `font.weight-black` | 900 | Black |

### Text Sizes

| Token | Size (px) | Line Height | Usage |
|-------|-----------|-------------|-------|
| `text.xs` | 12 | 1.5 | Labels, captions, badges |
| `text.sm` | 14 | 1.5 | Secondary text, table cells |
| `text.base` | 16 | 1.5 | Body text |
| `text.lg` | 18 | 1.5 | Lead paragraphs |
| `text.xl` | 20 | 1.5 | Section headings |
| `text.2xl` | 24 | 1.375 | Page subheadings |
| `text.3xl` | 30 | 1.375 | Page headings |
| `text.4xl` | 36 | 1.25 | Hero subtitles |
| `text.5xl` | 48 | 1 | Hero titles |
| `text.8xl` | 96 | 1 | Marketing display |

### Line Heights

| Token | Value | Usage |
|-------|-------|-------|
| `leading.tight` | 1.25 | Headings |
| `leading.snug` | 1.375 | Subheadings |
| `leading.normal` | 1.5 | Body text |
| `leading.relaxed` | 1.625 | Long-form reading |

## Spacing Scale

The spacing system is based on a **4px base unit**. All spacing values are multiples of 4.

| Token | Value (px) | Usage |
|-------|------------|-------|
| `space-2x` | 8 | Inline gaps, icon padding |
| `space-3x` | 12 | Form field internal padding |
| `space-4x` | 16 | Default gap, card padding |
| `space-6x` | 24 | Section padding |
| `space-8x` | 32 | Between form groups |
| `space-10x` | 40 | Between sections |
| `space-16x` | 64 | Major section separation |
| `space-24x` | 96 | Hero padding |
| `space-32x` | 128 | Page top padding |
| `space-48x` | 192 | Marketing sections |
| `space-64x` | 256 | Full-page sections |

**Layout tokens:**
- `page-margin`: 24px (horizontal padding on all pages)
- `page-width`: 1200px (standard content max-width)
- `ds.page-width`: 1400px (wider layouts, e.g., dashboard)
- `gap`: 24px (default grid gap)
- `gap-section`: 32px
- `gap-double`: 40px

## Border Radius

| Token | Value (px) | Usage |
|-------|------------|-------|
| `radius.sm` | 4 | Tags, small badges |
| `radius.md` | 6 | Buttons, inputs |
| `radius.lg` | 8 | Cards |
| `radius.xl` | 12 | Modals, panels |
| `radius.3xl` | 24 | Large feature cards |
| `geist.radius` | 6 | Default component radius |
| `geist.marketing-radius` | 8 | Marketing blocks |

## Shadows and Blur

| Token | Value | Usage |
|-------|-------|-------|
| `blur.sm` | 8 | Small dropdowns |
| `blur.md` | 12 | Popovers |
| `blur.xl` | 24 | Modals |
| `blur.2xl` | 40 | Backdrop filter |

Shadows are derived from the `theme.bg` and `theme.border` tokens. A shadow utility class is defined in `main.css`:
```css
.shadow-sm { box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05); }
.shadow-md { box-shadow: 0 4px 6px rgba(0, 0, 0, 0.08); }
.shadow-lg { box-shadow: 0 10px 15px rgba(0, 0, 0, 0.1); }
```

## Motion and Transitions

### Easing Functions

| Token | Value | Usage |
|-------|-------|-------|
| `ease.in` | `cubic-bezier(0.4, 0, 1, 1)` | Exits |
| `ease.out` | `cubic-bezier(0, 0, 0.2, 1)` | Entrances |
| `ease.in-out` | `cubic-bezier(0.4, 0, 0.2, 1)` | Transitions |
| `tw.ease` | `cubic-bezier(0.25, 0.1, 0.25, 1)` | Tailwind default |
| `motion-timing-swift` | `cubic-bezier(0.17, 0.88, 0.32, 1.1)` | Springy interactions |

### Durations

| Token | Value | Usage |
|-------|-------|-------|
| `default.transition-duration` | 150ms | Hover, focus |
| `tw.duration` | 200ms | Standard transitions |
| `tw.duration 2` | 150ms | Fast transitions |
| `motion-overlay-duration` | 300ms | Modals, drawers |
| `motion-popover-duration` | 200ms | Popovers, dropdowns |

## Z-Index Layers

| Token | Value | Usage |
|-------|-------|-------|
| `header.zindex` | 75 | Sticky header |
| `ds.z-drawer` | 200 | Side drawers |
| `ds.z-modal` | 300 | Modals |
| `ds.z-menu` | 2001 | Dropdown menus |
| `ds.z-toast` | 5000 | Toast notifications |
| `ds.z-tooltip` | 99999 | Tooltips |

## Layout Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `header.height` | 64 | Main header |
| `navbar.height` | 56 | Secondary navbar |
| `footer.height` | 79 | Footer |
| `sidebar.width` | 256 | Dashboard sidebar |
| `omniagent.content-max-width` | 700 | Search overlay content |
| `breakpoint.lg` | 961 | Large screen breakpoint |

## Responsive Breakpoints

Qatu uses Bulma's breakpoints plus one custom breakpoint:

| Name | Min Width | Target |
|------|-----------|--------|
| Mobile | 0 | Phones (up to 375px) |
| Tablet | 769px | Tablets (768–1024px) |
| Desktop | 1024px | Laptops (1024–1200px) |
| Widescreen | 1216px | Desktop monitors (1200–1400px) |
| Full HD | 1408px | Large monitors (1408px+) |
| `lg` (custom) | 961px | Transition between mobile and desktop nav |

**Mobile-first:** All styles are written mobile-first. Desktop styles are added via `@media (min-width: ...)`.

## Semantic Token Mapping

To decouple design tokens from their usage, a set of semantic tokens is defined:

| Semantic Token | Light Value | Dark Value | Usage |
|----------------|-------------|------------|-------|
| `--color-bg-page` | `#FFFFFF` | `#0A0A0A` | Page background |
| `--color-bg-surface` | `#F9FAFB` | `#1A1A1A` | Cards, panels |
| `--color-bg-elevated` | `#FFFFFF` | `#1F1F1F` | Modals, dropdowns |
| `--color-fg-primary` | `#1A1A1A` | `#EDEDED` | Primary text |
| `--color-fg-secondary` | `#7D7D7D` | `#A1A1A1` | Secondary text |
| `--color-fg-muted` | `#A1A1A1` | `#7D7D7D` | Placeholder, disabled |
| `--color-border` | `#EDEDED` | `#2E2E2E` | Default border |
| `--color-primary` | `#0090FF` | `#0090FF` | Primary action |
| `--color-success` | `#1A9338` | `#1A9338` | Success state |
| `--color-warning` | `#E79D13` | `#E79D13` | Warning state |
| `--color-error` | `#E5484D` | `#E5484D` | Error state |
| `--color-focus` | `#52A8FF` | `#52A8FF` | Focus ring |

These tokens switch automatically via `[data-theme="dark"]` selectors.

## Bulma Overrides

Bulma variables are overridden in `src/views/styles/bulma-overrides.scss` (or via CSS custom properties in `main.css`). The key overrides:

```css
:root {
  /* Bulma primary */
  --bulma-primary-h: 210;
  --bulma-primary-s: 100%;
  --bulma-primary-l: 50%;

  /* Bulma link */
  --bulma-link-h: 210;
  --bulma-link-s: 100%;
  --bulma-link-l: 50%;

  /* Bulma radius */
  --bulma-radius: 6px;
  --bulma-radius-small: 4px;
  --bulma-radius-large: 8px;

  /* Bulma font */
  --bulma-family-primary: 'GeistSans', 'Inter', sans-serif;
  --bulma-size-normal: 1rem;
  --bulma-size-small: 0.875rem;
  --bulma-size-medium: 1.125rem;
  --bulma-size-large: 1.25rem;
}
```

## Component Alignment

The following Bulma components map to the design tokens:

| Component | Bulma Class | Token Usage |
|-----------|-------------|-------------|
| Button (primary) | `.button.is-primary` | `color.blue-600`, `radius.md` |
| Button (danger) | `.button.is-danger` | `color.red-600`, `radius.md` |
| Input | `.input` | `radius.md`, `color.gray-500` border |
| Card | `.card` | `radius.lg`, `color.bg-surface` |
| Tag | `.tag` | `radius.sm`, status color |
| Notification | `.notification` | status color, `radius.md` |
| Modal | `.modal` | `radius.xl`, `ds.z-modal` |
| Navbar | `.navbar` | `header.height`, `ds.z-menu` |

## Dark Mode

Dark mode is implemented via the `data-theme="dark"` attribute on `<html>`:

```html
<html lang="en" data-theme="dark">
```

The theme can be toggled programmatically by a future user preference. The default is `light`. Dark mode tokens are defined in `tokens.css` under `[data-theme="dark"]`.

## Accessibility

- **Color contrast:** All text passes WCAG AA (4.5:1 for normal text, 3:1 for large text).
- **Focus indicators:** Every interactive element has a visible focus ring using `color.focus-color`.
- **Keyboard navigation:** All interactive elements are reachable via Tab. Modals trap focus.
- **Motion:** Respects `prefers-reduced-motion` to disable non-essential animations.
- **Semantic HTML:** Buttons are `<button>`, links are `<a>`, forms use `<label>`.
- **ARIA:** Modals use `role="dialog"`, dropdowns use `aria-expanded`, live regions for toasts.

## Naming Conventions

- **CSS custom properties:** kebab-case, prefixed with `--q-` for Qatu-specific tokens (e.g., `--q-color-primary`).
- **CSS classes:** kebab-case, prefixed with `q-` for custom components (e.g., `q-product-card`).
- **Bulma classes:** Used as-is for standard components (e.g., `button is-primary`).
- **Component files:** kebab-case (e.g., `product-card.js`, `product-card.css`).

## Token Build Process

1. Export tokens from Figma as DTCG JSON (`tokens.json`).
2. Place `tokens.json` in `src/views/styles/tokens/`.
3. Run `pnpm run tokens:build` (script uses `style-dictionary` or `theo`).
4. The build generates `tokens.css` with CSS custom properties.
5. Commit both `tokens.json` and `tokens.css`.
6. In CI, verify that `tokens.css` matches the committed version (no drift).

**NPM script:**
```json
{
  "scripts": {
    "tokens:build": "style-dictionary build --config ./style-dictionary.config.js"
  }
}
```

## Adding a New Token

1. Add the token to the Figma design system.
2. Export the updated `tokens.json`.
3. Add a semantic mapping in `tokens.css` if the token is used in multiple contexts.
4. Run `pnpm tokens:build`.
5. Update this document with the new token and its usage.
6. Commit both `tokens.json` and `tokens.css`.
7. Open a merge request with the `type::task` and `component::frontend` labels.

## References

- [Figma Design System](https://www.figma.com/design/CdDUOKZHnmoPbvgxMolUNE/Q-atu?node-id=9-1370&m=dev&t=Ybulw0EgYe4IZW5j-1)
- [Mockups Guide](Artifacts/Design/Mockups-Guide)
- [ADR-008: CSS Framework](Architecture/ADR/ADR-008-CSS-Framework)
- [ADR-007: Frontend Build Tool](Architecture/ADR/ADR-007-Frontend-Build-Tool)
- [Architecture/Frontend](Architecture/Frontend)
- Bulma documentation: https://bulma.io/documentation/
- DTCG specification: https://tr.designtokens.org/format/
- Style Dictionary: https://amzn.github.io/style-dictionary/