---
title: Mockups-Guide
---
# Mockups Guide

## Status
Approved by the team on 2026-10-09.

## Purpose
This guide explains how the team creates, reviews, and documents UI mockups for Qatu Marketplace before writing frontend or backend code. Mockups are the first step in the design-first workflow and serve as the visual contract between user stories and implementation.

## Why Mockups First

- **Reduce rework:** A mockup surfaces UX problems before code is written.
- **Align the team:** Everyone agrees on what a screen looks like before implementation.
- **Speed up estimation:** Story points are more accurate when the UI is understood.
- **Improve backend design:** Knowing the fields a screen needs clarifies the API contract.
- **Communicate with the Product Owner:** The practitioner reviews mockups during Sprint Planning and Sprint Review.

Mockups are **not** the final UI. They are a fast, low-fidelity representation of intent. The goal is alignment, not pixel-perfect design.

## Recommended Tool: Lovable.dev

The team uses [lovable.dev](https://lovable.dev) as the primary mockup tool.

### Why Lovable

- **AI-generated UI:** Describe a screen in plain English and Lovable generates a working React/Tailwind UI.
- **Fast iteration:** Change the prompt and regenerate in seconds.
- **Free tier:** Sufficient for mockup iteration.
- **Exports code:** The generated code can be copied as reference (not as production code; our frontend uses Vanilla JS).
- **Shareable links:** Each mockup has a URL the team can review asynchronously.
- **Responsive by default:** Lovable generates responsive layouts, useful for EP-11.

**Important:** Lovable generates React code. The team uses **Vanilla JavaScript** (per project constraints). Lovable output is used **only as a visual reference**, never copied into the repository. The frontend team recreates the layout using Bulma CSS and Vanilla JS.

### Alternative Tools

| Tool | When to Use |
|------|-------------|
| Figma | If a team member has design experience and needs precise control. |
| Excalidraw | Quick hand-drawn sketches for internal discussions. |
| Pen and paper | Fastest for early ideation; photograph and attach to the Wiki. |

## Screen Inventory

The following screens must be mocked up before their corresponding user stories enter a sprint. Screens are grouped by epic.

### EP-01: Authentication and User Management
- **SC-01:** Registration page (`/register`)
- **SC-02:** Login page (`/login`)
- **SC-03:** Profile page (`/profile`)

### EP-02: Product Catalog and Search
- **SC-04:** Home / Catalog page (`/`)
- **SC-05:** Search results with filters (`/products`)
- **SC-06:** Product detail page (`/products/:id`)

### EP-03: Shopping Cart and Checkout
- **SC-07:** Shopping cart page (`/cart`)
- **SC-08:** Checkout page (`/checkout`)
- **SC-09:** Order confirmation page (`/orders/:id/confirmation`)

### EP-04: Order Management
- **SC-10:** Buyer order history (`/orders`)
- **SC-11:** Seller order dashboard (`/seller/orders`)

### EP-05: Seller Management
- **SC-12:** Seller application form (`/seller/apply`)
- **SC-13:** Seller product list (`/seller/products`)
- **SC-14:** Create/edit product form (`/seller/products/new`)

### EP-06: Administration and Reporting
- **SC-15:** Admin seller application review (`/admin/seller-applications`)
- **SC-16:** Admin reports dashboard (`/admin/reports`)
- **SC-17:** Admin category management (`/admin/categories`)

### EP-07: Ratings and Communication
- **SC-18:** Product ratings panel (embedded in SC-06)
- **SC-19:** Conversations list (`/messages`)
- **SC-20:** Conversation detail (`/messages/:id`)

### EP-08: Notifications
- **SC-21:** Notifications panel (embedded in the navbar)

### EP-11: Responsive Frontend
- Each screen is mocked up in three viewports: desktop (1920x1080), tablet (768x1024), mobile (375x667).

## Prompt Structure for Lovable

Use the following prompt structure for consistent results.

### Template

```
Build a [screen name] for an online marketplace called Qatu.

Context:
- Qatu is a marketplace where sellers publish products and buyers purchase them.
- The user is a [role: buyer / seller / administrator].
- The screen is accessible at [route].

Layout:
- [Header: logo, search bar, cart icon, user menu]
- [Main content: describe sections]
- [Footer: links, copyright]

Components needed:
- [Bulma-style components: navbar, card, form, table, pagination, modal, etc.]

Data displayed:
- [List the fields the screen needs. This drives the API contract.]

Primary action:
- [The main action the user performs on this screen.]

Empty state:
- [What to show when there is no data.]

Error state:
- [What to show when something fails.]

Responsive:
- Desktop: [description]
- Tablet: [description]
- Mobile: [description]
```

### Example: SC-06 Product Detail

```
Build a product detail page for an online marketplace called Qatu.

Context:
- Qatu is a marketplace where sellers publish products and buyers purchase them.
- The user is a buyer.
- The screen is accessible at /products/:id.

Layout:
- Header with logo, search bar, cart icon, and user menu.
- Main content: two columns.
  - Left column: large product image with thumbnails below.
  - Right column: product name, price, stock status, seller name, category, a short description, and an "Add to cart" button.
- Below the fold: tabs for Description, Attributes (JSONB fields), and Ratings.
- Footer with links and copyright.

Components:
- Navbar (Bulma)
- Breadcrumb
- Card for the product
- Tabs for Description / Attributes / Ratings
- Star rating component
- "Add to cart" primary button
- Pagination for ratings

Data displayed:
- product.name, product.description, product.price, product.stock, product.state, product.category.name, product.seller.fullName, product.attributes (key-value list), product.averageRating, product.ratings[]

Primary action:
- Add to cart.

Empty state:
- If the product has no ratings: "No ratings yet. Be the first to rate this product."

Error state:
- If the product is not found: full-page 404 with a link back to the catalog.

Responsive:
- Desktop: two-column layout.
- Tablet: stacked layout with image on top.
- Mobile: single column, sticky "Add to cart" button at the bottom.
```

## Workflow

1. **Assign:** The Scrum Master assigns screens to team members during Sprint Planning. Each screen is linked to a user story.
2. **Draft:** The assigned member creates the mockup in Lovable using the prompt template.
3. **Review:** The team reviews the mockup asynchronously via the Lovable link. Comments are collected in the GitLab issue for the user story.
4. **Iterate:** The member updates the prompt and regenerates until the team agrees.
5. **Document:** The final mockup link is added to the user story issue and to this Wiki page under the corresponding screen.
6. **Approve:** The Product Owner reviews the mockup during Sprint Review and approves it.
7. **Implement:** The frontend team recreates the layout using Bulma and Vanilla JS. The Lovable output is never copied; it is a visual reference only.

## Mockup Tracking Table

| Screen ID | Name | Epic | User Story | Lovable Link | Status | Approved By |
|-----------|------|------|------------|--------------|--------|-------------|
| SC-01 | Registration page | EP-01 | US-01 | TBD | Draft | TBD |
| SC-02 | Login page | EP-01 | US-02 | TBD | Draft | TBD |
| SC-03 | Profile page | EP-01 | US-04 | TBD | Draft | TBD |
| SC-04 | Home / Catalog | EP-02 | US-05 | TBD | Draft | TBD |
| SC-05 | Search results | EP-02 | US-06 | TBD | Draft | TBD |
| SC-06 | Product detail | EP-02 | US-07 | TBD | Draft | TBD |
| SC-07 | Shopping cart | EP-03 | US-08, US-09 | TBD | Draft | TBD |
| SC-08 | Checkout | EP-03 | US-10 | TBD | Draft | TBD |
| SC-09 | Order confirmation | EP-03 | US-10 | TBD | Draft | TBD |
| SC-10 | Buyer order history | EP-04 | US-11 | TBD | Draft | TBD |
| SC-11 | Seller order dashboard | EP-04 | US-12, US-13 | TBD | Draft | TBD |
| SC-12 | Seller application | EP-05 | US-14 | TBD | Draft | TBD |
| SC-13 | Seller product list | EP-05 | US-16, US-17 | TBD | Draft | TBD |
| SC-14 | Create/edit product | EP-05 | US-16 | TBD | Draft | TBD |
| SC-15 | Admin seller review | EP-05 | US-15 | TBD | Draft | TBD |
| SC-16 | Admin reports | EP-06 | US-18 | TBD | Draft | TBD |
| SC-17 | Admin categories | EP-06 | US-19 | TBD | Draft | TBD |
| SC-18 | Ratings panel | EP-07 | US-20 | TBD | Draft | TBD |
| SC-19 | Conversations list | EP-07 | US-21, US-22 | TBD | Draft | TBD |
| SC-20 | Conversation detail | EP-07 | US-21, US-22 | TBD | Draft | TBD |
| SC-21 | Notifications panel | EP-08 | US-23 | TBD | Draft | TBD |

## Wireframe Style Guide

To keep mockups consistent across the team:

- **Colors:** Neutral for now. No palette has been decided. Use gray, white, and one accent color.
- **Typography:** System sans-serif (Lovable default).
- **Spacing:** Use a consistent 8px grid.
- **Buttons:** Primary (filled), secondary (outline), destructive (red outline).
- **Icons:** Use simple line icons.
- **Placeholder images:** Use a generic image placeholder (e.g., `https://placehold.co/400x400`).
- **Labels:** Every form field has a visible label above the input.

## Use Case Diagrams Reference

The mockups are informed by the use cases documented in `Project/Use-Cases`. The following use case diagrams are the primary reference for screen flows.

### Buyer Use Cases

```mermaid
graph LR
    B((Buyer))
    B --> BU01[Register]
    B --> BU02[Login]
    B --> BU03[Browse Catalog]
    B --> BU04[Search Product]
    B --> BU05[View Product Detail]
    B --> BU06[Add to Cart]
    B --> BU07[Checkout]
    B --> BU08[View Orders]
    B --> BU09[Rate Seller or Product]
    B --> BU10[Communicate about Product]
    B --> BU11[Social Login]
```

### Seller Use Cases

```mermaid
graph LR
    S((Seller))
    S --> SE01[Register]
    S --> SE02[Login]
    S --> SE03[Apply as Seller]
    S --> SE04[Manage Store]
    S --> SE05[Publish Product]
    S --> SE06[Unpublish Product]
    S --> SE07[Manage Orders]
    S --> SE08[Communicate about Product]
```

### Administrator Use Cases

```mermaid
graph LR
    A((Administrator))
    A --> AD01[Login]
    A --> AD02[Approve Seller]
    A --> AD03[View Reports]
    A --> AD04[Manage System]
```

## Adding a New Mockup

1. Identify the user story the screen supports.
2. Add a new row to the Mockup Tracking Table with a new SC-XX ID.
3. Create the mockup in Lovable using the prompt template.
4. Share the Lovable link with the team.
5. Collect feedback in the user story issue.
6. Update the tracking table with the final link and status.
7. Attach a screenshot of the mockup to the Wiki if the Lovable link is not stable.

## References
- Project/Use-Cases
- Artifacts/User-Stories
- Artifacts/Epics
- Architecture/Frontend
- ADR-008: CSS Framework
- Lovable: https://lovable.dev