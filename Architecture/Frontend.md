---
title: Frontend
---
# Frontend Architecture

> **Design System:** The visual design system, including tokens, typography, colors, spacing, and component alignment with Bulma, is documented in [Architecture/UI-Design-System](Architecture/UI-Design-System). The Figma source is the authoritative reference for all visual decisions.

## Overview
The Qatu Marketplace frontend is a Single Page Application (SPA) built with HTML, CSS, and Vanilla JavaScript. It follows the MVVM (Model-View-ViewModel) pattern and uses Vite as the build tool.

## Technology Stack

| Component | Technology |
|-----------|------------|
| Language | HTML5, CSS3, Vanilla JavaScript (ES2022) |
| Architecture | MVVM (Model-View-ViewModel) |
| Build Tool | Vite |
| Testing | Jasmine |
| Linting | ESLint |
| Formatting | Prettier |
| Pre-commit | Husky + lint-staged |
| HTTP Client | Fetch API |
| Routing | Lightweight client-side router (e.g., Navigo or custom) |
| CSS Framework | Bulma CSS + Custom Tokens (ADR-008) |
| State Management | Custom observable store or pub/sub pattern |

## MVVM Pattern

### Model
Location: `src/models`

Represents the data and business logic of the frontend. Models are plain JavaScript objects or classes that interact with the backend API.

- API clients: Functions for each API endpoint (e.g., `productApi.js`, `orderApi.js`)
- Data entities: Plain objects matching the API DTOs (e.g., `Product`, `Order`, `User`)
- Validation: Client-side validation rules for forms

### View
Location: `src/views`

Represents the user interface. Views are HTML templates with minimal logic. They are rendered by the ViewModel.

- HTML templates: One file per screen or component (e.g., `product-list.html`, `product-detail.html`, `cart.html`)
- CSS: Modular CSS files or CSS modules
- Static assets: Images, fonts, icons

### ViewModel
Location: `src/viewmodels`

Contains the presentation logic and state for each view. ViewModels are plain JavaScript classes or objects that bind data to the view and handle user interactions.

- State: Local state for the view
- Methods: Event handlers, data fetching, navigation
- Bindings: Observables or event emitters that notify the view of state changes

## Folder Structure

```text
src/
├── models/
│   ├── api/
│   ├── entities/
│   └── validation/
├── views/
│   ├── components/
│   ├── pages/
│   └── styles/
├── viewmodels/
│   ├── components/
│   └── pages/
├── router/
├── store/
├── utils/
├── assets/
└── main.js
```

## Routing

A lightweight client-side router handles navigation between views without full page reloads. Routes are defined in `src/router/routes.js`. Each route maps a URL path to a View and its corresponding ViewModel.

Example routes:
- `/` - Home
- `/products` - Product catalog
- `/products/:id` - Product detail
- `/cart` - Shopping cart
- `/checkout` - Checkout
- `/login` - Login
- `/register` - Registration
- `/seller` - Seller dashboard
- `/admin` - Admin panel

## State Management

A simple observable store or pub/sub pattern is used to manage shared state (e.g., authenticated user, cart items). The store is located in `src/store/`. Components subscribe to state changes and update the view accordingly.

## API Communication

All API calls are made using the Fetch API. A base API client in `src/models/api/client.js` handles:
- Base URL configuration
- JWT attachment from Supabase Auth session
- Error handling and response parsing
- Request/response interceptors

## Authentication

Supabase Auth is used for authentication. The frontend uses the Supabase JavaScript client to:
- Register and log in users
- Manage sessions
- Retrieve JWT for API calls
- Handle social login (if implemented)

The authenticated user's JWT is attached to all API requests. The backend verifies the JWT and enforces Row Level Security.

## Responsive Design

The frontend uses Bulma CSS as the primary CSS framework (ADR-008). Bulma is imported in `main.js` and provides responsive components, a Flexbox grid, and Sass/CSS variable customization. Dark mode is implemented using Bulma's native theme support.

## Testing

Jasmine is used for unit and spec testing. Tests are colocated with source files or in a `spec/` directory. Tests run in the browser and in Node.js via the Jasmine CLI. Playwright can be added later for end-to-end testing if needed.

## Build and Development

Vite is used for development and production builds. The development server starts instantly and provides hot module replacement. Production builds are optimized and output to `dist/`.

Scripts:
- `npm run dev` - Start development server
- `npm run build` - Production build
- `npm run preview` - Preview production build
- `npm run test` - Run Jasmine tests
- `npm run lint` - Run ESLint
- `npm run format` - Run Prettier

## Deployment

The frontend is deployed as a static site to Render or a compatible platform. The build output in `dist/` is served. Environment variables for the API base URL and Supabase credentials are injected at build time via Vite's `import.meta.env`.

## References
- ADR-007: Frontend Build Tool
- ADR-006: Testing Framework