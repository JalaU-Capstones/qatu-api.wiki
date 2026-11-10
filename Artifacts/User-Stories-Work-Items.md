---
title: User-Stories-Work-Items
---
# User Stories as Work Items

## Status
Approved by the team on 2026-10-05.

## Purpose
This document provides the exact configuration for creating each User Story as a Work Item in GitLab. GitLab does not have a native "User Story" work item type at the subgroup level. Epics are the only work item that can be created at the subgroup level. Therefore, User Stories are created as **Issues** at the **project (repository) level** and linked to their parent Epic and to the `api` or `client` repository.

This page is the single source of truth for creating the Product Backlog in GitLab. The descriptive content of each User Story (narrative, acceptance criteria) is in `Artifacts/User-Stories`. This page focuses on the GitLab configuration fields.

## Strategy for Creating User Stories

### Why Issues at the Project Level
- GitLab allows Epics at the subgroup level, but Issues, Tasks, and Incidents must be created in a project.
- User Stories are the primary unit of work in the Product Backlog. They are created as Issues in the repository where the majority of the work occurs.
- If a User Story affects both repositories, the Issue is created in the **primary repository** and the other repository is referenced in the description and the `repo::` labels.

### Work Item Type
- All User Stories are created as **Issue** type.
- Child items (e.g., frontend and backend subtasks) can be created as **Task** type and linked to the parent Issue.
- Bugs discovered during development are created as **Issue** with the `type::bug` label.
- Spikes are already documented as ADRs and do not need to be recreated as work items. If additional spikes are needed, they are created as **Issue** with the `type::spike` label.

### Primary Repository Assignment

| Story ID | Primary Repository | Secondary Repository |
|----------|-------------------|----------------------|
| US-01 | api | client |
| US-02 | api | client |
| US-03 | client | api |
| US-04 | api | client |
| US-05 | api | client |
| US-06 | api | client |
| US-07 | api | client |
| US-08 | api | client |
| US-09 | api | client |
| US-10 | api | client |
| US-11 | api | client |
| US-12 | api | client |
| US-13 | api | client |
| US-14 | api | client |
| US-15 | api | client |
| US-16 | api | client |
| US-17 | api | client |
| US-18 | api | client |
| US-19 | api | client |
| US-20 | api | client |
| US-21 | api | client |
| US-22 | api | client |
| US-23 | api | client |
| US-24 | api | None |
| US-25 | api | None |
| US-26 | api | None |
| US-27 | api | None |
| US-28 | client | None |
| US-29 | api | client |
| US-30 | api | None |
| US-31 | api | None |
| US-32 | api | None |
| US-33 | api | client |
| US-34 | api | None |
| US-35 | api | client |
| US-36 | api | client |

### How to Create a User Story Issue

1. Navigate to the primary repository:
   - API: `https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/-/issues/new`
   - Client: `https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/client/-/issues/new`
2. Enter the **Title** exactly as specified (e.g., `US-01: Buyer Registration`).
3. Copy the **Description** from the corresponding block below.
4. Set the **Type** to `Issue`.
5. Apply the **Labels** listed.
6. Set the **Milestone** (assigned during Sprint Planning, leave empty for now).
7. Set the **Epic** to the parent Epic (e.g., `EP-01: Authentication and User Management`).
8. Set the **Assignee** (assigned during Sprint Planning, leave empty for now).
9. Click **Create issue**.
10. If the story affects the secondary repository, create a reference in the secondary repository's issue board by adding a note or creating a linked Task.

### Linking to the Parent Epic

After creating the Issue, link it to the parent Epic:
1. Open the Issue.
2. In the right sidebar, find **Epic**.
3. Select the corresponding Epic (e.g., `EP-01: Authentication and User Management`).
4. Save.

Alternatively, use the quick action in the description or a comment: `/epic &<epic_id>`.

### Creating Child Tasks (Optional)

For stories that affect both repositories, create child Tasks:
1. Open the parent Issue.
2. Click **Add task** or use the **Child items** widget.
3. Create a Task for the secondary repository, e.g., "US-01 (Client): Registration form UI".
4. Link the Task to the secondary repository by referencing it in the description.

Child Tasks inherit the labels of the parent unless overridden. They are used to track granular work and are not counted separately in velocity.

---

## EP-01: Authentication and User Management

### US-01: Buyer Registration

**Title:** `US-01: Buyer Registration`

**Type:** Issue

**Description:**
## User Story
As a visitor, I want to register as a buyer so that I can purchase products.

## Acceptance Criteria

```gherkin
Scenario: Successful registration
  Given I am an unauthenticated visitor on the registration page
  When I enter a valid email, password, username, and full name
  And I submit the registration form
  Then a new user is created in Supabase Auth
  And a profile record is created with the buyer role
  And I am redirected to the home page
  And I receive a valid JWT session

Scenario: Email already registered
  Given I am on the registration page
  When I enter an email that already exists
  And I submit the registration form
  Then I see an error message "Email already registered"
  And no new user is created

Scenario: Invalid email format
  Given I am on the registration page
  When I enter an invalid email format
  And I submit the registration form
  Then I see a field-level validation error

Scenario: Weak password
  Given I am on the registration page
  When I enter a password that does not meet minimum requirements
  And I submit the registration form
  Then I see an error message describing the password requirements
```

## Technical Notes
- Backend: `POST /v1/auth/register`, Supabase Auth integration, `profiles` table insert.
- Frontend: Registration form, validation, Supabase Auth `signUp`.
- RLS: New profile must be readable by the owner and admins only.

## Definition of Done
- Code reviewed and merged.
- Unit tests pass (backend and frontend).
- Integration test for registration flow passes.
- Acceptance criteria verified.
- API documentation updated if endpoints changed.
- Wiki updated if architectural decisions changed.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Project/Use-Cases](Project/Use-Cases)
- [Architecture/Security](Architecture/Security)
- [Architecture/API-Design](Architecture/API-Design)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::authentication`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::3`

**Milestone:** TBD (assign during Sprint Planning)

**Epic:** EP-01: Authentication and User Management

**Assignees:** TBD

---

### US-02: Buyer Login

**Title:** `US-02: Buyer Login`

**Type:** Issue

**Description:**
## User Story
As a buyer, I want to log in so that I can access my account.

## Acceptance Criteria

```gherkin
Scenario: Successful login
  Given I am a registered buyer on the login page
  When I enter my valid email and password
  And I submit the login form
  Then I receive a valid JWT session
  And I am redirected to the home page

Scenario: Invalid credentials
  Given I am on the login page
  When I enter an invalid email or password
  And I submit the login form
  Then I see an error message "Invalid credentials"
  And I remain on the login page

Scenario: Unconfirmed email
  Given I am on the login page
  When I enter credentials for an unconfirmed email
  Then I see a message prompting me to confirm my email
```

## Technical Notes
- Backend: JWT verification middleware, Supabase Auth integration.
- Frontend: Login form, Supabase Auth `signInWithPassword`, token storage in memory.
- No new endpoint required if using Supabase Auth client directly; backend verifies JWT.

## Definition of Done
- Code reviewed and merged.
- Unit tests pass.
- Acceptance criteria verified.
- Wiki updated if needed.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Security](Architecture/Security)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::authentication`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::2`

**Milestone:** TBD

**Epic:** EP-01: Authentication and User Management

**Assignees:** TBD

---

### US-03: Social Login

**Title:** `US-03: Social Login`

**Type:** Issue

**Description:**

## User Story
As a buyer, I want to log in with a social provider so that I can access my account without a password.

## Acceptance Criteria

```gherkin
Scenario: Successful Google login
  Given I am on the login page
  When I click "Continue with Google"
  And I authorize the application in the Google consent screen
  Then I am redirected back to the application
  And I receive a valid JWT session
  And I am logged in as a buyer

Scenario: User denies authorization
  Given I am on the login page
  When I click "Continue with Google"
  And I deny the authorization
  Then I am redirected back to the login page
  And I see a message "Authorization cancelled"

Scenario: First-time social login creates profile
  Given I am a first-time user logging in with Google
  When I authorize the application
  Then a profile record is created with the buyer role
  And I am redirected to the home page
```

## Technical Notes
- Frontend: Supabase Auth `signInWithOAuth`, social provider buttons.
- Backend: No additional endpoint; JWT is verified as usual.
- Supabase dashboard: Configure Google (and optionally GitHub) as OAuth providers.

## Definition of Done
- Code reviewed and merged.
- Unit tests pass.
- Acceptance criteria verified.
- Supabase OAuth providers configured.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [ADR-003: Authentication Provider](Architecture/ADR/ADR-003-Authentication-Provider)

**Labels:**
- `type::feature`
- `priority::could`
- `status::todo`
- `epic::authentication`
- `repo::client`
- `component::frontend`
- `estimate::5`

**Milestone:** TBD

**Epic:** EP-01: Authentication and User Management

**Assignees:** TBD

---

### US-04: Profile Management

**Title:** `US-04: Profile Management`

**Type:** Issue

**Description:**R
## User Story
As a buyer, I want to view and edit my profile so that my information is up to date.

## Acceptance Criteria

```gherkin
Scenario: View own profile
  Given I am an authenticated user
  When I navigate to my profile page
  Then I see my username, full name, avatar, and bio

Scenario: Update profile
  Given I am an authenticated user on my profile page
  When I modify my full name, bio, or avatar
  And I save the changes
  Then the profile is updated in the database
  And I see a confirmation message

Scenario: Update with invalid data
  Given I am on my profile page
  When I enter invalid data (e.g., too long bio)
  And I save the changes
  Then I see validation errors
  And the profile is not updated
```

## Technical Notes
- Backend: `GET /v1/profiles/:id`, `PATCH /v1/profiles/me`.
- Frontend: Profile page, form validation.
- RLS: Users can select and update their own profile.

## Definition of Done
- Code reviewed and merged.
- Unit tests pass.
- Integration test for profile update passes.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/API-Design](Architecture/API-Design)
- [Architecture/Data-Model](Architecture/Data-Model)


**Labels:**
- `type::feature`
- `priority::should`
- `status::todo`
- `epic::authentication`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::3`

**Milestone:** TBD

**Epic:** EP-01: Authentication and User Management

**Assignees:** TBD

---

### US-35: Auth Session Refactor (HttpOnly Cookies)

**Title:** `US-35: Auth Session Refactor (HttpOnly Cookies)`

**Type:** Issue

**Description:**
## User Story
As a security-conscious developer, I want the authentication session to use HttpOnly cookies instead of `localStorage` so that XSS attacks cannot exfiltrate the session token, and so that the platform meets pre-release security standards.

## Acceptance Criteria

```gherkin
Scenario: Login sets HttpOnly cookie
  Given I am a registered buyer on the login page
  When I submit valid credentials
  Then the backend responds with Set-Cookie headers containing the access and refresh tokens
  And the cookies are HttpOnly, Secure, and SameSite=Strict (or Lax)
  And no token is exposed in the JSON response body
  And the frontend stores no token in localStorage or sessionStorage

Scenario: Authenticated requests use the cookie
  Given I am authenticated with a valid HttpOnly cookie
  When I make a request to a protected endpoint
  Then the browser automatically includes the cookie
  And the backend extracts the token from the cookie instead of the Authorization header
  And the request succeeds with the correct user identity

Scenario: Access token refresh
  Given my access token has expired
  And my refresh token is still valid
  When I make a request to a protected endpoint
  Then the backend returns 401 with a REFRESH_REQUIRED code
  And the frontend calls POST /v1/auth/refresh
  And the backend issues new access and refresh cookies
  And the original request is retried automatically

Scenario: Logout clears the session
  Given I am authenticated with a valid HttpOnly cookie
  When I call POST /v1/auth/logout
  Then the backend invalidates the session on Supabase
  And the response clears both cookies (Set-Cookie with Max-Age=0)
  And subsequent requests to protected endpoints return 401

Scenario: Current user endpoint
  Given I have a valid HttpOnly cookie
  When I call GET /v1/auth/me
  Then I receive my user profile and roles
  And the response contains no token (the token lives only in the cookie)

Scenario: Cookie flags are enforced
  Given a response that sets a session cookie
  Then the cookie has HttpOnly; Secure; SameSite=Strict; Path=/
  And the cookie value is not readable from document.cookie
```

## Technical Notes
- Backend: add `POST /v1/auth/logout`, `GET /v1/auth/me`, `POST /v1/auth/refresh` endpoints.
- Backend: replace `authMiddleware` bearer-token extraction with cookie-based extraction (with a fallback to Bearer token backward compatibility during migration).
- Frontend: remove `localStorage` usage from `authStore` (or repurpose it for non-sensitive UI state).
- Frontend: use `credentials: 'include'` on all authenticated requests (`apiFetch` helper).
- Frontend: automatically call `/refresh` on 401 with `REFRESH_REQUIRED` (retry once, then redirect to `/login`).
- Requires CORS update: `Access-Control-Allow-Credentials: true` + specific origin (no wildcard).
- CSRF protection required: either double-submit cookie or Origin/Referer validation.
- See ADR-012 for the decision rationale and SP-12 for the design analysis.

## Definition of Done
- Code reviewed and merged.
- Unit tests pass (backend + frontend).
- Integration test with a real browser (Puppeteer) verifying the full login → refresh → logout cycle.
- Cookie flags verified in DevTools (HttpOnly, Secure, SameSite).
- No token present in `localStorage`, `sessionStorage`, or JSON response bodies.
- OWASP Top 10 CSRF + XSS mitigations verified.
- API documentation (OpenAPI) updated with the new endpoints and cookie security scheme.
- Wiki updated with ADR-012 and SP-12.

## References
- [Artifacts/User-Stories](User-Stories.md)
- [ADR-012: Auth Session (HttpOnly Cookies)](../Architecture/ADR/ADR-012-Auth-Session-HttpOnly)
- [SP-12: Auth Session Spike](../Methodology/Spikes-and-PoC/SP-12-Auth-Session-HttpOnly)
- [GitLab issue api#36](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/-/work_items/36)

**Labels:**
- `type::feature`
- `priority::must`
- `status::done`
- `epic::authentication`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::5`

**Milestone:** TBD

**Epic:** EP-01: Authentication and User Management

**Assignees:** TBD

---

## EP-02: Product Catalog and Search

### US-05: Browse Catalog

**Title:** `US-05: Browse Catalog`

**Type:** Issue

**Description:**

## User Story
As a buyer, I want to browse the product catalog so that I can discover products.

## Acceptance Criteria

```gherkin
Scenario: View published products
  Given I am a visitor on the catalog page
  When the page loads
  Then I see a paginated grid of published products
  And each product shows name, price, and thumbnail

Scenario: Empty catalog
  Given there are no published products
  When I visit the catalog page
  Then I see an empty state message "No products available"

Scenario: Pagination
  Given there are more than 20 published products
  When I view the catalog page
  Then I see the first 20 products
  And I see pagination controls
  When I click "Next page"
  Then I see the next set of products
```

## Technical Notes
- Backend: `GET /v1/products?page=1&per_page=20`.
- Frontend: Catalog page, product grid, pagination component.
- RLS: Published products are publicly readable.

## Definition of Done
- Code reviewed and merged.
- Unit tests pass.
- Integration test for product listing passes.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/API-Design](Architecture/API-Design)
- [Architecture/Data-Model](Architecture/Data-Model)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::catalog`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::3`

**Milestone:** TBD

**Epic:** EP-02: Product Catalog and Search

**Assignees:** TBD

---

### US-06: Search Products

**Title:** `US-06: Search Products`

**Type:** Issue

**Description:**

## User Story
As a buyer, I want to search for products by keyword and filters so that I can find what I need.

## Acceptance Criteria

```gherkin
Scenario: Search by keyword
  Given I am on the catalog page
  When I enter "phone" in the search field
  And I submit the search
  Then I see products whose name or description contains "phone"

Scenario: Filter by category
  Given I am on the catalog page
  When I select the category "Electronics"
  Then I see only products in the "Electronics" category

Scenario: Filter by price range
  Given I am on the catalog page
  When I set a price range from 100 to 500
  Then I see only products with a price between 100 and 500

Scenario: Combined search and filters
  Given I am on the catalog page
  When I enter "phone" and select "Electronics" and set a price range
  Then I see products matching all criteria

Scenario: No results
  Given I am on the catalog page
  When I search for a term with no matches
  Then I see a "No results found" message
  And I see suggestions to modify the search
```

## Technical Notes
- Backend: `GET /v1/products?search=&category_id=&min_price=&max_price=`.
- Frontend: Search bar, filter panel, results grid.
- Database: Indexes on `name`, `description`, `category_id`, `price`.

## Definition of Done
- Code reviewed and merged.
- Unit tests pass.
- Integration test for search and filters passes.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/API-Design](Architecture/API-Design)
- [Architecture/Data-Model](Architecture/Data-Model)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::catalog`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::5`

**Milestone:** TBD

**Epic:** EP-02: Product Catalog and Search

**Assignees:** TBD

---

### US-07: View Product Detail

**Title:** `US-07: View Product Detail`

**Type:** Issue

**Description:**

## User Story
As a buyer, I want to view product details so that I can make an informed purchase decision.

## Acceptance Criteria

```gherkin
Scenario: View product detail
  Given I am on the catalog page
  When I click on a product
  Then I see the product detail page with name, description, price, stock, seller, category, attributes, and ratings

Scenario: Product not found
  Given I navigate to a product URL that does not exist
  Then I see a 404 not-found page

Scenario: Unpublished product
  Given I navigate to an unpublished product URL
  Then I see a 404 not-found page
```

## Technical Notes
- Backend: `GET /v1/products/:id`.
- Frontend: Product detail page, rating display.
- RLS: Public read of published products.

## Definition of Done
- Code reviewed and merged.
- Unit tests pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/API-Design](Architecture/API-Design)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::catalog`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::3`

**Milestone:** TBD

**Epic:** EP-02: Product Catalog and Search

**Assignees:** TBD

---

## EP-03: Shopping Cart and Checkout

### US-08: Add to Cart

**Title:** `US-08: Add to Cart`

**Type:** Issue

**Description:**

## User Story
As a buyer, I want to add products to my cart so that I can purchase multiple items at once.

## Acceptance Criteria

```gherkin
Scenario: Add product to empty cart
  Given I am an authenticated buyer viewing a product
  When I click "Add to cart"
  Then the product is added to my cart with quantity 1
  And I see a confirmation message
  And the cart indicator updates

Scenario: Add same product again
  Given the product is already in my cart
  When I click "Add to cart" again
  Then the quantity is incremented by 1
  And the cart total updates

Scenario: Add out-of-stock product
  Given a product has stock 0
  When I click "Add to cart"
  Then I see an error message "Product out of stock"
  And the product is not added

Scenario: Unauthenticated user
  Given I am not authenticated
  When I click "Add to cart"
  Then I am redirected to the login page
```

## Technical Notes
- Backend: `POST /v1/cart/items`, `cart_items` table.
- Frontend: Add to cart button, cart indicator.
- RLS: Cart items accessible only by owner.

## Definition of Done
- Code reviewed and merged.
- Unit tests pass.
- Integration test for add-to-cart passes.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/API-Design](Architecture/API-Design)
- [Architecture/Data-Model](Architecture/Data-Model)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::cart`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::3`

**Milestone:** TBD

**Epic:** EP-03: Shopping Cart and Checkout

**Assignees:** TBD

---

### US-09: Update or Remove Cart Items

**Title:** `US-09: Update or Remove Cart Items`

**Type:** Issue

**Description:**

## User Story
As a buyer, I want to update or remove items in my cart so that I can control my order.

## Acceptance Criteria

```gherkin
Scenario: Update quantity
  Given I have a product in my cart with quantity 1
  When I change the quantity to 3
  Then the cart is updated with quantity 3
  And the total is recalculated

Scenario: Remove item
  Given I have items in my cart
  When I click "Remove" on a product
  Then the product is removed from the cart
  And the total is recalculated

Scenario: Clear cart
  Given I have items in my cart
  When I click "Clear cart"
  Then all items are removed
  And I see an empty cart
```

## Technical Notes
- Backend: `PATCH /v1/cart/items/:id`, `DELETE /v1/cart/items/:id`, `DELETE /v1/cart`.
- Frontend: Cart page, quantity controls, remove buttons.

## Definition of Done
- Code reviewed and merged.
- Unit tests pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/API-Design](Architecture/API-Design)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::cart`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::2`

**Milestone:** TBD

**Epic:** EP-03: Shopping Cart and Checkout

**Assignees:** TBD

---

### US-10: Checkout

**Title:** `US-10: Checkout`

**Type:** Issue

**Description:**

## User Story
As a buyer, I want to checkout so that I can place an order.

## Acceptance Criteria

```gherkin
Scenario: Successful checkout
  Given I am an authenticated buyer with items in my cart
  And all products are in stock
  When I confirm the checkout
  Then an order is created with order items
  And product stock is decremented
  And a payment record is created with status pending
  And the cart is cleared
  And an OrderPlaced event is published to RabbitMQ
  And I am redirected to the order confirmation page

Scenario: Insufficient stock during checkout
  Given I have a product in my cart
  And the product stock has become insufficient
  When I confirm the checkout
  Then the transaction is rolled back
  And I see an error message "Insufficient stock for [product]"
  And the cart is not cleared

Scenario: Empty cart
  Given I have no items in my cart
  When I navigate to checkout
  Then I see a message "Your cart is empty"
  And I cannot proceed

Scenario: Concurrent checkout
  Given two buyers attempt to purchase the last unit of a product
  When both submit checkout at the same time
  Then only one order succeeds
  And the other receives a stock error

Scenario: Transaction failure
  Given a database error occurs during checkout
  When I confirm the checkout
  Then the transaction is rolled back
  And I see a generic error message
  And the error is logged
```

## Technical Notes
- Backend: `POST /v1/orders`, transaction with row-level locking.
- RabbitMQ: Publish `OrderPlaced` event.
- Frontend: Checkout page, confirmation page.
- Domain: `OrderPricingService`, `InventoryService`.

## Definition of Done
- Code reviewed and merged.
- Unit and integration tests pass (concurrency, rollback, event publish).
- Acceptance criteria verified.
- API documentation updated.
- Performance baseline documented.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Project/Use-Cases](Project/Use-Cases)
- [Architecture/Backend](Architecture/Backend)
- [Architecture/Data-Model](Architecture/Data-Model)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::cart`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `component::database`
- `estimate::8`

**Milestone:** TBD

**Epic:** EP-03: Shopping Cart and Checkout

**Assignees:** TBD

---

## EP-04: Order Management

### US-11: View Order History

**Title:** `US-11: View Order History`

**Type:** Issue

**Description:**

## User Story
As a buyer, I want to view my order history so that I can track my purchases.

## Acceptance Criteria

```gherkin
Scenario: View own orders
  Given I am an authenticated buyer
  When I navigate to the orders page
  Then I see a paginated list of my orders
  And each order shows ID, date, status, and total

Scenario: No orders
  Given I have no orders
  When I navigate to the orders page
  Then I see an empty state message "No orders yet"

Scenario: Cannot see other buyers' orders
  Given I am an authenticated buyer
  When I try to access another buyer's order
  Then I receive a 403 Forbidden response
```

## Technical Notes
- Backend: `GET /v1/orders`.
- Frontend: Orders page, order list component.
- RLS: Buyers see only their own orders.

## Definition of Done
- Code reviewed and merged.
- Unit and integration tests pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/API-Design](Architecture/API-Design)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::orders`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::3`

**Milestone:** TBD

**Epic:** EP-04: Order Management

**Assignees:** TBD

---

### US-12: Seller View Orders

**Title:** `US-12: Seller View Orders`

**Type:** Issue

**Description:**

## User Story
As a seller, I want to view orders for my products so that I can fulfill them.

## Acceptance Criteria

```gherkin
Scenario: View orders containing own products
  Given I am an authenticated seller
  When I navigate to the seller orders dashboard
  Then I see orders that contain my products
  And each order shows buyer, products, quantity, and status

Scenario: Seller cannot see orders without their products
  Given I am an authenticated seller
  When I view the orders dashboard
  Then I do not see orders that do not contain my products
```

## Technical Notes
- Backend: `GET /v1/orders` with role-based filtering (RLS).
- Frontend: Seller orders dashboard.
- RLS: Sellers see orders containing their products only.

## Definition of Done
- Code reviewed and merged.
- Unit and integration tests pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Security](Architecture/Security)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::orders`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::5`

**Milestone:** TBD

**Epic:** EP-04: Order Management

**Assignees:** TBD

---

### US-13: Update Order Status

**Title:** `US-13: Update Order Status`

**Type:** Issue

**Description:**

## User Story
As a seller, I want to update the order status so that buyers know the progress.

## Acceptance Criteria

```gherkin
Scenario: Update order status
  Given I am an authenticated seller viewing an order with my product
  When I change the status from "confirmed" to "shipped"
  Then the order status is updated
  And the buyer receives a notification

Scenario: Invalid status transition
  Given an order is in "delivered" status
  When I attempt to change it to "pending"
  Then I receive an error "Invalid status transition"
  And the status is not changed

Scenario: Update other seller's order
  Given I am an authenticated seller
  When I attempt to update an order that does not contain my products
  Then I receive a 403 Forbidden response
```

## Technical Notes
- Backend: `PATCH /v1/orders/:id/status`.
- Domain: State machine for order status transitions.
- RabbitMQ: Publish `OrderStatusChanged` event; consumer creates notification.
- Frontend: Status update control.

## Definition of Done
- Code reviewed and merged.
- Unit and integration tests pass (state transitions, notifications).
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Backend](Architecture/Backend)
- [Project/Use-Cases](Project/Use-Cases)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::orders`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::3`

**Milestone:** TBD

**Epic:** EP-04: Order Management

**Assignees:** TBD

---

## EP-05: Seller Management

### US-14: Apply as Seller

**Title:** `US-14: Apply as Seller`

**Type:** Issue

**Description:**

## User Story
As a buyer, I want to apply to become a seller so that I can sell products.

## Acceptance Criteria

```gherkin
Scenario: Submit seller application
  Given I am an authenticated buyer with no pending application
  When I fill in the seller application form and submit
  Then a seller_application is created with status "pending"
  And I see a confirmation message

Scenario: Duplicate application
  Given I already have a pending seller application
  When I try to submit another one
  Then I see an error "You already have a pending application"

Scenario: Already a seller
  Given I already have the seller role
  When I navigate to the application page
  Then I see a message "You are already a seller"
```

## Technical Notes
- Backend: `POST /v1/seller-applications`, `GET /v1/seller-applications/me`.
- Frontend: Seller application form.
- RLS: Users see only their own applications.

## Definition of Done
- Code reviewed and merged.
- Unit and integration tests pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/API-Design](Architecture/API-Design)
- [Architecture/Data-Model](Architecture/Data-Model)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::seller`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::5`

**Milestone:** TBD

**Epic:** EP-05: Seller Management

**Assignees:** TBD

---

### US-15: Approve or Reject Seller Application

**Title:** `US-15: Approve or Reject Seller Application`

**Type:** Issue

**Description:**

## User Story
As an admin, I want to approve or reject seller applications so that only legitimate sellers can sell.

## Acceptance Criteria

```gherkin
Scenario: Approve application
  Given I am an authenticated admin
  And there is a pending seller application
  When I approve the application
  Then the application status becomes "approved"
  And the applicant receives the seller role
  And a SellerApproved event is published
  And the applicant is notified

Scenario: Reject application
  Given I am an authenticated admin
  And there is a pending seller application
  When I reject the application
  Then the application status becomes "rejected"
  And the applicant is notified

Scenario: Non-admin access
  Given I am not an admin
  When I try to access the seller applications admin page
  Then I receive a 403 Forbidden response
```

## Technical Notes
- Backend: `GET /v1/admin/seller-applications`, `PATCH /v1/admin/seller-applications/:id`.
- RabbitMQ: Publish `SellerApproved` or `SellerRejected`.
- RLS: Admin-only access.
- Frontend: Admin seller applications page.

## Definition of Done
- Code reviewed and merged.
- Unit and integration tests pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Project/Use-Cases](Project/Use-Cases)
- [Architecture/Security](Architecture/Security)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::seller`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::5`

**Milestone:** TBD

**Epic:** EP-05: Seller Management

**Assignees:** TBD

---

### US-16: Create and Publish Product

**Title:** `US-16: Create and Publish Product`

**Type:** Issue

**Description:**

## User Story
As a seller, I want to create and publish a product so that buyers can see it.

## Acceptance Criteria

```gherkin
Scenario: Create draft product
  Given I am an authenticated seller
  When I fill in product details and save as draft
  Then a product is created with state "draft"
  And I see a confirmation message

Scenario: Publish product
  Given I have a draft product
  When I click "Publish"
  Then the product state becomes "published"
  And the product appears in the public catalog

Scenario: Validation errors
  Given I am creating a product
  When I submit with missing required fields or invalid price
  Then I see field-level validation errors
  And the product is not created
```

## Technical Notes
- Backend: `POST /v1/products`, `PATCH /v1/products/:id/publish`.
- Frontend: Product creation form, publish button.
- JSONB: `attributes` column for flexible product data.
- RLS: Sellers manage their own products.

## Definition of Done
- Code reviewed and merged.
- Unit and integration tests pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/API-Design](Architecture/API-Design)
- [Architecture/Data-Model](Architecture/Data-Model)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::seller`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::5`

**Milestone:** TBD

**Epic:** EP-05: Seller Management

**Assignees:** TBD

---

### US-17: Unpublish Product

**Title:** `US-17: Unpublish Product`

**Type:** Issue

**Description:**

## User Story
As a seller, I want to unpublish a product so that it is no longer available.

## Acceptance Criteria

```gherkin
Scenario: Unpublish product
  Given I have a published product
  When I click "Unpublish"
  Then the product state becomes "unpublished"
  And the product no longer appears in the public catalog

Scenario: Unpublish other seller's product
  Given I am an authenticated seller
  When I attempt to unpublish a product that does not belong to me
  Then I receive a 403 Forbidden response
```

## Technical Notes
- Backend: `PATCH /v1/products/:id/unpublish`.
- Frontend: Unpublish button.
- RLS: Sellers manage their own products.

## Definition of Done
- Code reviewed and merged.
- Unit and integration tests pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/API-Design](Architecture/API-Design)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::seller`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::2`

**Milestone:** TBD

**Epic:** EP-05: Seller Management

**Assignees:** TBD

---

## EP-06: Administration and Reporting

### US-18: View Reports

**Title:** `US-18: View Reports`

**Type:** Issue

**Description:**

## User Story
As an admin, I want to view sales, user, and product reports so that I can monitor the marketplace.

## Acceptance Criteria

```gherkin
Scenario: View sales report
  Given I am an authenticated admin
  When I navigate to the reports page
  Then I see sales statistics (total revenue, orders by period)

Scenario: View user report
  Given I am an authenticated admin
  When I view the user report
  Then I see counts of buyers, sellers, and pending applications

Scenario: View product report
  Given I am an authenticated admin
  When I view the product report
  Then I see counts of published, draft, and unpublished products
  And top-selling products
```

## Technical Notes
- Backend: `GET /v1/admin/reports/sales`, `GET /v1/admin/reports/users`, `GET /v1/admin/reports/products`.
- Frontend: Reports page with charts and tables.
- Aggregation queries on orders, order_items, products, profiles.

## Definition of Done
- Code reviewed and merged.
- Unit and integration tests pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/API-Design](Architecture/API-Design)

**Labels:**
- `type::feature`
- `priority::should`
- `status::todo`
- `epic::admin`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::8`

**Milestone:** TBD

**Epic:** EP-06: Administration and Reporting

**Assignees:** TBD

---

### US-19: Manage Categories

**Title:** `US-19: Manage Categories`

**Type:** Issue

**Description:**

## User Story
As an admin, I want to manage categories so that products are organized.

## Acceptance Criteria

```gherkin
Scenario: Create category
  Given I am an authenticated admin
  When I create a category with a name
  Then the category is created
  And it appears in the category list

Scenario: Update category
  Given a category exists
  When I update its name
  Then the category is updated

Scenario: Delete category
  Given a category exists with no products
  When I delete it
  Then the category is removed

Scenario: Delete category in use
  Given a category has products assigned
  When I try to delete it
  Then I see an error "Category in use"
```

## Technical Notes
- Backend: `POST /v1/admin/categories`, `PATCH /v1/admin/categories/:id`, `DELETE /v1/admin/categories/:id`.
- Frontend: Category management page.
- RLS: Admin-only access.

## Definition of Done
- Code reviewed and merged.
- Unit and integration tests pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/API-Design](Architecture/API-Design)

**Labels:**
- `type::feature`
- `priority::should`
- `status::todo`
- `epic::admin`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::3`

**Milestone:** TBD

**Epic:** EP-06: Administration and Reporting

**Assignees:** TBD

---

## EP-07: Ratings and Communication

### US-20: Rate Product or Seller

**Title:** `US-20: Rate Product or Seller`

**Type:** Issue

**Description:**

## User Story
As a buyer, I want to rate a product or seller after purchase so that I can share my experience.

## Acceptance Criteria

```gherkin
Scenario: Rate product after purchase
  Given I have a delivered order for a product
  When I submit a rating (1-5) with an optional comment
  Then the rating is stored
  And the product's average rating is updated

Scenario: Rate seller after purchase
  Given I have a delivered order from a seller
  When I submit a seller rating
  Then the rating is stored
  And the seller's average rating is updated

Scenario: Rate without purchase
  Given I have not purchased the product
  When I try to submit a rating
  Then I receive a 403 Forbidden response

Scenario: Duplicate rating
  Given I already rated the product
  When I try to submit another rating
  Then I receive a 409 Conflict response
```

## Technical Notes
- Backend: `POST /v1/ratings`, `GET /v1/products/:id/ratings`, `GET /v1/sellers/:id/ratings`.
- Domain: `RatingEligibilityService` verifies delivered purchase.
- RLS: Only buyers with delivered orders can insert ratings.

## Definition of Done
- Code reviewed and merged.
- Unit and integration tests pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Backend](Architecture/Backend)
- [Project/Use-Cases](Project/Use-Cases)

**Labels:**
- `type::feature`
- `priority::should`
- `status::todo`
- `epic::ratings`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::5`

**Milestone:** TBD

**Epic:** EP-07: Ratings and Communication

**Assignees:** TBD

---

### US-21: Contact Seller

**Title:** `US-21: Contact Seller`

**Type:** Issue

**Description:**

## User Story
As a buyer, I want to contact a seller about a product so that I can ask questions.

## Acceptance Criteria

```gherkin
Scenario: Start conversation
  Given I am an authenticated buyer on a product page
  When I click "Contact seller" and send a message
  Then a conversation is created (or reused if existing)
  And the message is stored
  And the seller receives a notification

Scenario: Reuse existing conversation
  Given a conversation already exists between me and the seller for the product
  When I send a new message
  Then the message is added to the existing conversation

Scenario: Empty message
  Given I am sending a message
  When I submit an empty message
  Then I see a validation error
```

## Technical Notes
- Backend: `POST /v1/conversations`, `POST /v1/conversations/:id/messages`.
- RabbitMQ: Publish `MessageSent` event.
- Frontend: Contact seller button, conversation view.
- RLS: Only participants access conversations and messages.

## Definition of Done
- Code reviewed and merged.
- Unit and integration tests pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Data-Model](Architecture/Data-Model)
- [Architecture/API-Design](Architecture/API-Design)

**Labels:**
- `type::feature`
- `priority::should`
- `status::todo`
- `epic::ratings`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::5`

**Milestone:** TBD

**Epic:** EP-07: Ratings and Communication

**Assignees:** TBD

---

### US-22: Reply to Buyer Messages

**Title:** `US-22: Reply to Buyer Messages`

**Type:** Issue

**Description:**

## User Story
As a seller, I want to reply to buyer messages so that I can provide support.

## Acceptance Criteria

```gherkin
Scenario: Reply to message
  Given I am an authenticated seller with an existing conversation
  When I send a reply
  Then the message is stored
  And the buyer receives a notification

Scenario: View conversations list
  Given I am an authenticated seller
  When I navigate to my messages
  Then I see a list of conversations I am a participant in

Scenario: Access other conversation
  Given a conversation I am not a participant in
  When I try to access its messages
  Then I receive a 403 Forbidden response
```

## Technical Notes
- Backend: `GET /v1/conversations`, `POST /v1/conversations/:id/messages`.
- RabbitMQ: Publish `MessageSent` event.
- Frontend: Messages list, conversation view.
- RLS: Only participants access conversations and messages.

## Definition of Done
- Code reviewed and merged.
- Unit and integration tests pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Data-Model](Architecture/Data-Model)

**Labels:**
- `type::feature`
- `priority::should`
- `status::todo`
- `epic::ratings`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `estimate::3`

**Milestone:** TBD

**Epic:** EP-07: Ratings and Communication

**Assignees:** TBD

---

## EP-08: Notifications

### US-23: Receive Notifications

**Title:** `US-23: Receive Notifications`

**Type:** Issue

**Description:**

## User Story
As a user, I want to receive notifications for order updates and messages so that I stay informed.

## Acceptance Criteria

```gherkin
Scenario: Receive order notification
  Given I am a buyer with a delivered order
  When the seller updates the order status
  Then I receive a notification

Scenario: Receive message notification
  Given I am a seller
  When a buyer sends me a message
  Then I receive a notification

Scenario: View notifications
  Given I have notifications
  When I open the notifications panel
  Then I see a list of notifications with timestamps

Scenario: Mark as read
  Given I have unread notifications
  When I click on a notification
  Then it is marked as read

Scenario: Mark all as read
  Given I have multiple unread notifications
  When I click "Mark all as read"
  Then all notifications are marked as read
```

## Technical Notes
- Backend: `GET /v1/notifications`, `PATCH /v1/notifications/:id/read`, `PATCH /v1/notifications/read-all`.
- RabbitMQ: Consumer creates notifications from `OrderStatusChanged`, `MessageSent`, `SellerApproved` events.
- Frontend: Notification panel, unread badge.
- RLS: Users see only their own notifications.

## Definition of Done
- Code reviewed and merged.
- Unit and integration tests pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Backend](Architecture/Backend)
- [Architecture/Data-Model](Architecture/Data-Model)

**Labels:**
- `type::feature`
- `priority::should`
- `status::todo`
- `epic::notifications`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `component::infrastructure`
- `estimate::5`

**Milestone:** TBD

**Epic:** EP-08: Notifications

**Assignees:** TBD

---

## EP-09: Security and Compliance

### US-24: Input Validation

**Title:** `US-24: Input Validation`

**Type:** Issue

**Description:**

## User Story
As a security-conscious developer, I want input validation on all endpoints so that the API is protected against injection and malformed data.

## Acceptance Criteria

```gherkin
Scenario: Valid input
  Given a request with valid input
  When it reaches the endpoint
  Then it is processed normally

Scenario: Invalid input
  Given a request with missing or invalid fields
  When it reaches the endpoint
  Then the request is rejected with 400
  And the response includes field-level errors

Scenario: SQL injection attempt
  Given a request with SQL injection in a field
  When it reaches the endpoint
  Then the input is escaped and treated as data
  And no SQL is executed from the input
```

## Technical Notes
- Backend: Joi schemas for all request bodies, query params, and route params.
- Middleware: Validation middleware applied to all routes.
- Sequelize: Parameterized queries.

## Definition of Done
- Code reviewed and merged.
- Unit tests for validation middleware pass.
- Acceptance criteria verified.
- API documentation updated with validation rules.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Security](Architecture/Security)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::security`
- `repo::api`
- `component::backend`
- `security`
- `estimate::5`

**Milestone:** TBD

**Epic:** EP-09: Security and Compliance

**Assignees:** TBD

---

### US-25: Row Level Security Policies

**Title:** `US-25: Row Level Security Policies`

**Type:** Issue

**Description:**

## User Story
As a security-conscious developer, I want RLS policies on all tables so that data access is restricted by role and ownership.

## Acceptance Criteria

```gherkin
Scenario: Buyer cannot see other buyers' orders
  Given I am an authenticated buyer
  When I query orders
  Then I only see my own orders

Scenario: Seller cannot see other sellers' products
  Given I am an authenticated seller
  When I query products
  Then I can see all published products
  But I can only modify my own products

Scenario: Admin can see all
  Given I am an authenticated admin
  When I query any table
  Then I can see all rows

Scenario: Unauthenticated access denied
  Given I am not authenticated
  When I try to query protected tables
  Then I receive no rows or an auth error
```

## Technical Notes
- Backend: SQL migrations create RLS policies.
- Supabase Auth: `auth.uid()` used in policies.
- Tables: profiles, user_roles, seller_applications, categories, products, orders, order_items, payments, ratings, conversations, messages, notifications, cart_items.

## Definition of Done
- Code reviewed and merged.
- RLS policies created in migrations.
- Integration tests verify access control for each role.
- Acceptance criteria verified.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Security](Architecture/Security)
- [Architecture/Data-Model](Architecture/Data-Model)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::security`
- `repo::api`
- `component::backend`
- `component::database`
- `security`
- `estimate::8`

**Milestone:** TBD

**Epic:** EP-09: Security and Compliance

**Assignees:** TBD

---

### US-26: Rate Limiting and Secure Headers

**Title:** `US-26: Rate Limiting and Secure Headers`

**Type:** Issue

**Description:**

## User Story
As a security-conscious developer, I want rate limiting and secure headers so that the API is hardened.

## Acceptance Criteria

```gherkin
Scenario: Rate limit exceeded
  Given I make more than 100 requests per minute from the same IP to a public endpoint
  When I make another request
  Then I receive 429 Too Many Requests
  And the response includes X-RateLimit headers

Scenario: Security headers present
  Given any response from the API
  Then it includes Helmet security headers (CSP, HSTS, X-Frame-Options, etc.)
```

## Technical Notes
- Backend: `express-rate-limit`, `helmet`.
- Rate limits: 10 req/min (auth), 100 req/min (public), 1000 req/min (authenticated).

## Definition of Done
- Code reviewed and merged.
- Unit tests for rate limiting and headers pass.
- Acceptance criteria verified.
- API documentation updated.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Security](Architecture/Security)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::security`
- `repo::api`
- `component::backend`
- `security`
- `estimate::3`

**Milestone:** TBD

**Epic:** EP-09: Security and Compliance

**Assignees:** TBD

---

## EP-10: Performance and Availability

### US-27: Performance Tests

**Title:** `US-27: Performance Tests`

**Type:** Issue

**Description:**

## User Story
As a developer, I want to run performance tests with k6 so that I can identify bottlenecks before release.

## Acceptance Criteria

```gherkin
Scenario: Run load test
  Given the API is running in staging
  When I run the k6 load test script
  Then I receive a report with response times, throughput, and error rate

Scenario: Identify bottleneck
  Given the load test results
  When the p95 response time exceeds 500ms
  Then the test is marked as failed
  And the bottleneck is investigated

Scenario: Performance baseline
  Given a fresh deployment
  When performance tests pass
  Then the baseline is documented in the Wiki
```

## Technical Notes
- k6 scripts in `performance/` directory.
- Scenarios: load, stress, spike.
- Metrics: p95 response time, throughput, error rate.

## Definition of Done
- Code reviewed and merged.
- k6 scripts committed.
- Performance baseline documented in Wiki.
- Acceptance criteria verified.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Testing-Strategy](Architecture/Testing-Strategy)

**Labels:**
- `type::task`
- `priority::should`
- `status::todo`
- `epic::performance`
- `repo::api`
- `component::backend`
- `component::infrastructure`
- `estimate::5`

**Milestone:** TBD

**Epic:** EP-10: Performance and Availability

**Assignees:** TBD

---

## EP-11: Responsive Frontend

### US-28: Responsive Design

**Title:** `US-28: Responsive Design`

**Type:** Issue

**Description:**

## User Story
As a buyer, I want the frontend to be responsive so that I can use it on any device.

## Acceptance Criteria

```gherkin
Scenario: Desktop view
  Given I open the frontend on a desktop (1920x1080)
  Then the layout uses the full width appropriately
  And all elements are visible

Scenario: Tablet view
  Given I open the frontend on a tablet (768x1024)
  Then the layout adapts (grid or stacked)
  And all elements are usable

Scenario: Mobile view
  Given I open the frontend on a mobile device (375x667)
  Then the layout stacks vertically
  And the navigation is a hamburger menu
  And all elements are reachable

Scenario: Touch interactions
  Given I am on a touch device
  When I tap buttons and links
  Then they respond appropriately
```

## Technical Notes
- CSS: Grid, Flexbox, media queries, mobile-first.
- Testing: Browser emulators, real devices if available.
- Lighthouse: Mobile score >= 80.

## Definition of Done
- Code reviewed and merged.
- Manual testing on desktop, tablet, and mobile.
- Lighthouse audit passes.
- Acceptance criteria verified.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Frontend](Architecture/Frontend)

**Labels:**
- `type::feature`
- `priority::must`
- `status::todo`
- `epic::frontend`
- `repo::client`
- `component::frontend`
- `estimate::8`

**Milestone:** TBD

**Epic:** EP-11: Responsive Frontend

**Assignees:** TBD

---

## EP-12: Infrastructure and DevOps

### US-29: CI/CD Pipeline

**Title:** `US-29: CI/CD Pipeline`

**Type:** Issue

**Description:**

## User Story
As a developer, I want a CI/CD pipeline that runs lint, tests, and build so that merges are safe.

## Acceptance Criteria

```gherkin
Scenario: Pipeline runs on merge request
  Given I open a merge request
  When the pipeline runs
  Then linting, unit tests, integration tests, and build execute
  And the MR is blocked if any stage fails

Scenario: Successful pipeline
  Given all stages pass
  Then the merge request can be merged

Scenario: Failed pipeline
  Given a stage fails
  Then the merge request is blocked
  And the failure is visible in the MR
```

## Technical Notes
- GitLab CI: `.gitlab-ci.yml` in each repository.
- Stages: lint, test, build.
- Artifacts: coverage reports, build output.

## Definition of Done
- Code reviewed and merged.
- Pipeline runs successfully on a test merge request.
- Acceptance criteria verified.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Deployment-and-Environments](Architecture/Deployment-and-Environments)

**Labels:**
- `type::task`
- `priority::must`
- `status::todo`
- `epic::devops`
- `repo::api`
- `repo::client`
- `component::infrastructure`
- `component::backend`
- `component::frontend`
- `estimate::5`

**Milestone:** TBD

**Epic:** EP-12: Infrastructure and DevOps

**Assignees:** TBD

---

### US-30: Automated Migrations

**Title:** `US-30: Automated Migrations`

**Type:** Issue

**Description:**

## User Story
As a developer, I want automated database migrations so that schema changes are applied consistently.

## Acceptance Criteria

```gherkin
Scenario: Migration runs on deployment
  Given a new migration is committed
  When the deployment runs
  Then the migration is applied to the database

Scenario: Rollback
  Given a migration causes issues
  When I run the rollback command
  Then the migration is reverted

Scenario: Seeders run in staging
  Given the staging database is empty
  When seeders run
  Then roles, categories, and admin user are created
```

## Technical Notes
- Sequelize migrations in `src/infrastructure/persistence/migrations`.
- Migrations run on deployment via `npx sequelize-cli db:migrate`.
- Seeders create roles, categories, admin user.

## Definition of Done
- Code reviewed and merged.
- Migration runs successfully in staging.
- Rollback tested.
- Acceptance criteria verified.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Deployment-and-Environments](Architecture/Deployment-and-Environments)
- [Architecture/Data-Model](Architecture/Data-Model)

**Labels:**
- `type::task`
- `priority::must`
- `status::todo`
- `epic::devops`
- `repo::api`
- `component::infrastructure`
- `component::backend`
- `component::database`
- `estimate::3`

**Milestone:** TBD

**Epic:** EP-12: Infrastructure and DevOps

**Assignees:** TBD

---

### US-36: Containerize api + client for DevOps Lab Week 2

**Title:** `US-36: Containerize api + client for DevOps Lab Week 2`

**Type:** Issue

**Description:**
## User Story
As a developer of Qatu Marketplace, I want the full stack (api, client, database, broker) to be containerized with multi-stage Dockerfiles, a dev/prod compose topology, and GHCR-published images, so that the team has reproducible builds, prod parity, secure-by-default configuration, and satisfies the DevOps Lab Week 2 requirements.

## Acceptance Criteria

```gherkin
Scenario: Dev environment is reproducible
  Given a fresh clone of `api` and `client`
  When the developer runs `cp .env.example .env` in both repos and `docker compose -f docker-compose.yml -f docker-compose.dev.yml up`
  Then all containers (api, client, postgres, rabbitmq) start healthy
  And the api is reachable at http://localhost:3000/v1
  And the client is reachable at http://localhost:5173
  And postgres is reachable only via pgAdmin at http://localhost:8080
  And rabbitmq management is reachable only at http://localhost:15672

Scenario: Prod environment serves the SPA via nginx
  Given the built multi-stage images
  When the operator runs `docker compose -f docker-compose.yml -f docker-compose.prod.yml up`
  Then nginx serves the SPA on port 80
  And nginx proxies `/v1/` to `api:3000`
  And postgres and rabbitmq are NOT reachable from the host (only `expose`)
  And migrations run automatically before the api accepts traffic

Scenario: Images are small and secure
  Given the built images
  When I run `docker images`
  Then the api image is under 200 MB
  And the client image is under 40 MB
  And neither image contains build tools (TypeScript compiler, dev dependencies)
  And both containers run as non-root users
  And both containers have `security_opt: no-new-privileges` and `cap_drop: ALL`

Scenario: Configuration is externalized
  Given the running containers
  When I grep for hardcoded ports, hosts, or secrets in Dockerfiles, compose files, and source
  Then no hardcoded values are found
  And every configuration value comes from `.env` with a sensible default (`${VAR:-default}`)
  And a `.env.example` exists in both repos documenting every variable

Scenario: Images are published to GHCR
  Given the `publish-image.yml` workflow in both repos
  When a `v*` tag is pushed
  Then the workflow builds and pushes `ghcr.io/jalau-capstones/qatu-api:<tag>` and `ghcr.io/jalau-capstones/qatu-client:<tag>`
  And the same images are also tagged `:latest`
  And `docker pull ghcr.io/jalau-capstones/qatu-api:latest` works
```

## Technical Notes
- Design decisions: [SP-16](../Methodology/Spikes-and-PoC/SP-16-Containerization) and [ADR-016](../Architecture/ADR/ADR-016-Containerization).
- Deadline: 2026-11-08, 23:59 UTC-4.
- Runtime images: `node:22-alpine` (api), `nginx:1.27-alpine` (client).
- Migrations automated via `api/docker/entrypoint.sh`.
- Full deliverables and best-practice checklist: [issue #37](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/-/work_items/37).

## Definition of Done
- Code reviewed and merged.
- Both Dockerfiles build.
- Dev and prod compose topologies verified end-to-end.
- Migrations run on api startup against an empty DB.
- GHCR workflow produces both images.
- `api/.docs/CONTAINERIZATION.md` and `client/.docs/CONTAINERIZATION.md` exist.

## References
- [Artifacts/User-Stories](User-Stories.md)
- [SP-16: Containerization](../Methodology/Spikes-and-PoC/SP-16-Containerization)
- [ADR-016: Containerization](../Architecture/ADR/ADR-016-Containerization)
- [GitLab issue api#37](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/-/work_items/37)

**Labels:**
- `type::feature`
- `priority::must`
- `status::done`
- `epic::devops`
- `repo::api`
- `repo::client`
- `component::infrastructure`
- `estimate::8`

**Milestone:** TBD

**Epic:** EP-12: Infrastructure and DevOps

**Assignees:** TBD

---

## EP-13: Documentation and API Contract

### US-31: OpenAPI Specification

**Title:** `US-31: OpenAPI Specification`

**Type:** Issue

**Description:**

## User Story
As a developer, I want an OpenAPI specification so that the API is documented and testable.

## Acceptance Criteria

```gherkin
Scenario: OpenAPI file exists
  Given the API repository
  Then there is an openapi.yaml file with all endpoints, schemas, and examples

Scenario: Spec is valid
  When I validate the OpenAPI file with a validator
  Then it is valid with no errors

Scenario: Spec is complete
  Then every endpoint has a description, parameters, and response schemas
```

## Technical Notes
- File: `src/presentation/docs/openapi.yaml`.
- Spec: OpenAPI 3.0.
- Validation: `swagger-cli validate` or online validator.

## Definition of Done
- Code reviewed and merged.
- Specification validated.
- All endpoints documented.
- Acceptance criteria verified.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/API-Design](Architecture/API-Design)

**Labels:**
- `type::documentation`
- `priority::must`
- `status::todo`
- `epic::documentation`
- `repo::api`
- `component::backend`
- `estimate::5`

**Milestone:** TBD

**Epic:** EP-13: Documentation and API Contract

**Assignees:** TBD

---

### US-32: Swagger UI

**Title:** `US-32: Swagger UI`

**Type:** Issue

**Description:**

## User Story
As a developer, I want Swagger UI available in development so that I can explore the API.

## Acceptance Criteria

```gherkin
Scenario: Access Swagger UI
  Given the API is running in development
  When I navigate to /api-docs
  Then I see the Swagger UI with all endpoints

Scenario: Try endpoint
  Given I am in Swagger UI
  When I authorize with a JWT and try an endpoint
  Then the request is sent and the response is displayed
```

## Technical Notes
- Library: `swagger-ui-express`.
- Route: `/api-docs`.
- Serves the `openapi.yaml` specification.

## Definition of Done
- Code reviewed and merged.
- Swagger UI accessible in development.
- Acceptance criteria verified.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/API-Design](Architecture/API-Design)

**Labels:**
- `type::documentation`
- `priority::must`
- `status::todo`
- `epic::documentation`
- `repo::api`
- `component::backend`
- `estimate::2`

**Milestone:** TBD

**Epic:** EP-13: Documentation and API Contract

**Assignees:** TBD

---

## EP-14: Testing and Quality

### US-33: Unit Tests

**Title:** `US-33: Unit Tests`

**Type:** Issue

**Description:**

## User Story
As a developer, I want unit tests for all use cases so that regressions are caught early.

## Acceptance Criteria

```gherkin
Scenario: Unit tests run locally
  Given the codebase
  When I run npm test
  Then all unit tests execute and pass

Scenario: Unit tests run in CI
  Given a merge request
  When the pipeline runs
  Then unit tests execute and block merge on failure

Scenario: Coverage target
  Given backend unit tests
  Then coverage is at least 80%
  Given frontend unit tests
  Then coverage is at least 70%
```

## Technical Notes
- Backend: Vitest + Supertest.
- Frontend: Jasmine.
- Coverage: `vitest --coverage`, Jasmine coverage reporter.

## Definition of Done
- Code reviewed and merged.
- Unit tests pass locally and in CI.
- Coverage targets met.
- Acceptance criteria verified.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Testing-Strategy](Architecture/Testing-Strategy)
- [ADR-006: Testing Framework](Architecture/ADR/ADR-006-Testing-Framework)

**Labels:**
- `type::task`
- `priority::must`
- `status::todo`
- `epic::testing`
- `repo::api`
- `repo::client`
- `component::backend`
- `component::frontend`
- `technical-debt`
- `estimate::8`

**Milestone:** TBD

**Epic:** EP-14: Testing and Quality

**Assignees:** TBD

---

### US-34: Integration Tests

**Title:** `US-34: Integration Tests`

**Type:** Issue

**Description:**

## User Story
As a developer, I want integration tests with Testcontainers so that database and messaging interactions are verified.

## Acceptance Criteria

```gherkin
Scenario: Integration tests run with real PostgreSQL
  Given Testcontainers is configured
  When I run integration tests
  Then a PostgreSQL container is started
  And tests run against the real database

Scenario: Integration tests run with real RabbitMQ
  Given Testcontainers is configured
  When I run integration tests
  Then a RabbitMQ container is started
  And tests publish and consume messages

Scenario: Integration tests in CI
  Given a merge request
  When the pipeline runs
  Then integration tests execute with Testcontainers
```

## Technical Notes
- Testcontainers: `@testcontainers/postgresql`, `@testcontainers/rabbitmq`.
- Tests run against real infrastructure, no mocks.
- CI: Docker-in-Docker or GitLab services.

## Definition of Done
- Code reviewed and merged.
- Integration tests pass locally and in CI.
- Acceptance criteria verified.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Architecture/Testing-Strategy](Architecture/Testing-Strategy)
- [ADR-006: Testing Framework](Architecture/ADR/ADR-006-Testing-Framework)

**Labels:**
- `type::task`
- `priority::must`
- `status::todo`
- `epic::testing`
- `repo::api`
- `component::backend`
- `component::database`
- `component::infrastructure`
- `technical-debt`
- `estimate::8`

**Milestone:** TBD

**Epic:** EP-14: Testing and Quality

**Assignees:** TBD

---

## Summary Table for Bulk Creation

This table summarizes the fields needed for creating each Issue. Use it as a checklist when creating the work items in GitLab.

| Story ID | Title | Type | Primary Repo | Labels | Epic | SP |
|----------|-------|------|--------------|--------|------|-----|
| US-01 | US-01: Buyer Registration | Issue | api | type::feature, priority::must, status::done, epic::authentication, repo::api, repo::client, component::backend, component::frontend, estimate::3 | EP-01 | 3 |
| US-02 | US-02: Buyer Login | Issue | api | type::feature, priority::must, status::done, epic::authentication, repo::api, repo::client, component::backend, component::frontend, estimate::2 | EP-01 | 2 |
| US-03 | US-03: Social Login | Issue | client | type::feature, priority::could, status::todo, epic::authentication, repo::client, component::frontend, estimate::5 | EP-01 | 5 |
| US-04 | US-04: Profile Management | Issue | api | type::feature, priority::should, status::todo, epic::authentication, repo::api, repo::client, component::backend, component::frontend, estimate::3 | EP-01 | 3 |
| US-05 | US-05: Browse Catalog | Issue | api | type::feature, priority::must, status::done, epic::catalog, repo::api, repo::client, component::backend, component::frontend, estimate::3 | EP-02 | 3 |
| US-06 | US-06: Search Products | Issue | api | type::feature, priority::must, status::done, epic::catalog, repo::api, repo::client, component::backend, component::frontend, estimate::5 | EP-02 | 5 |
| US-07 | US-07: View Product Detail | Issue | api | type::feature, priority::must, status::done, epic::catalog, repo::api, repo::client, component::backend, component::frontend, estimate::3 | EP-02 | 3 |
| US-08 | US-08: Add to Cart | Issue | api | type::feature, priority::must, status::done, epic::cart, repo::api, repo::client, component::backend, component::frontend, estimate::3 | EP-03 | 3 |
| US-09 | US-09: Update or Remove Cart Items | Issue | api | type::feature, priority::must, status::done, epic::cart, repo::api, repo::client, component::backend, component::frontend, estimate::2 | EP-03 | 2 |
| US-10 | US-10: Checkout | Issue | api | type::feature, priority::must, status::done, epic::cart, repo::api, repo::client, component::backend, component::frontend, component::database, estimate::8 | EP-03 | 8 |
| US-11 | US-11: View Order History | Issue | api | type::feature, priority::must, status::done, epic::orders, repo::api, repo::client, component::backend, component::frontend, estimate::3 | EP-04 | 3 |
| US-12 | US-12: Seller View Orders | Issue | api | type::feature, priority::must, status::todo, epic::orders, repo::api, repo::client, component::backend, component::frontend, estimate::5 | EP-04 | 5 |
| US-13 | US-13: Update Order Status | Issue | api | type::feature, priority::must, status::todo, epic::orders, repo::api, repo::client, component::backend, component::frontend, estimate::3 | EP-04 | 3 |
| US-14 | US-14: Apply as Seller | Issue | api | type::feature, priority::must, status::todo, epic::seller, repo::api, repo::client, component::backend, component::frontend, estimate::5 | EP-05 | 5 |
| US-15 | US-15: Approve or Reject Seller Application | Issue | api | type::feature, priority::must, status::todo, epic::seller, repo::api, repo::client, component::backend, component::frontend, estimate::5 | EP-05 | 5 |
| US-16 | US-16: Create and Publish Product | Issue | api | type::feature, priority::must, status::todo, epic::seller, repo::api, repo::client, component::backend, component::frontend, estimate::5 | EP-05 | 5 |
| US-17 | US-17: Unpublish Product | Issue | api | type::feature, priority::must, status::todo, epic::seller, repo::api, repo::client, component::backend, component::frontend, estimate::2 | EP-05 | 2 |
| US-18 | US-18: View Reports | Issue | api | type::feature, priority::should, status::todo, epic::admin, repo::api, repo::client, component::backend, component::frontend, estimate::8 | EP-06 | 8 |
| US-19 | US-19: Manage Categories | Issue | api | type::feature, priority::should, status::todo, epic::admin, repo::api, repo::client, component::backend, component::frontend, estimate::3 | EP-06 | 3 |
| US-20 | US-20: Rate Product or Seller | Issue | api | type::feature, priority::should, status::todo, epic::ratings, repo::api, repo::client, component::backend, component::frontend, estimate::5 | EP-07 | 5 |
| US-21 | US-21: Contact Seller | Issue | api | type::feature, priority::should, status::todo, epic::ratings, repo::api, repo::client, component::backend, component::frontend, estimate::5 | EP-07 | 5 |
| US-22 | US-22: Reply to Buyer Messages | Issue | api | type::feature, priority::should, status::todo, epic::ratings, repo::api, repo::client, component::backend, component::frontend, estimate::3 | EP-07 | 3 |
| US-23 | US-23: Receive Notifications | Issue | api | type::feature, priority::should, status::todo, epic::notifications, repo::api, repo::client, component::backend, component::frontend, component::infrastructure, estimate::5 | EP-08 | 5 |
| US-24 | US-24: Input Validation | Issue | api | type::feature, priority::must, status::done, epic::security, repo::api, component::backend, security, estimate::5 | EP-09 | 5 |
| US-25 | US-25: Row Level Security Policies | Issue | api | type::feature, priority::must, status::todo, epic::security, repo::api, component::backend, component::database, security, estimate::8 | EP-09 | 8 |
| US-26 | US-26: Rate Limiting and Secure Headers | Issue | api | type::feature, priority::must, status::todo, epic::security, repo::api, component::backend, security, estimate::3 | EP-09 | 3 |
| US-27 | US-27: Performance Tests | Issue | api | type::task, priority::should, status::todo, epic::performance, repo::api, component::backend, component::infrastructure, estimate::5 | EP-10 | 5 |
| US-28 | US-28: Responsive Design | Issue | client | type::feature, priority::must, status::todo, epic::frontend, repo::client, component::frontend, estimate::8 | EP-11 | 8 |
| US-29 | US-29: CI/CD Pipeline | Issue | api | type::task, priority::must, status::done, epic::devops, repo::api, repo::client, component::infrastructure, component::backend, component::frontend, estimate::5 | EP-12 | 5 |
| US-30 | US-30: Automated Migrations | Issue | api | type::task, priority::must, status::done, epic::devops, repo::api, component::infrastructure, component::backend, component::database, estimate::3 | EP-12 | 3 |
| US-31 | US-31: OpenAPI Specification | Issue | api | type::documentation, priority::must, status::done, epic::documentation, repo::api, component::backend, estimate::5 | EP-13 | 5 |
| US-32 | US-32: Swagger UI | Issue | api | type::documentation, priority::must, status::todo, epic::documentation, repo::api, component::backend, estimate::2 | EP-13 | 2 |
| US-33 | US-33: Unit Tests | Issue | api | type::task, priority::must, status::todo, epic::testing, repo::api, repo::client, component::backend, component::frontend, technical-debt, estimate::8 | EP-14 | 8 |
| US-34 | US-34: Integration Tests | Issue | api | type::task, priority::must, status::todo, epic::testing, repo::api, component::backend, component::database, component::infrastructure, technical-debt, estimate::8 | EP-14 | 8 |
| US-35 | US-35: Auth Session Refactor (HttpOnly Cookies) | Issue | api | type::feature, priority::must, status::done, epic::authentication, repo::api, repo::client, component::backend, component::frontend, estimate::5 | EP-01 | 5 |
| US-36 | US-36: Containerize api + client (DevOps Lab Week 2) | Issue | api | type::feature, priority::must, status::done, epic::devops, repo::api, repo::client, component::infrastructure, estimate::8 | EP-12 | 8 |

## Notes

- **Milestone:** Left as TBD. Milestones are assigned during Sprint Planning.
- **Assignees:** Left as TBD. Assignees are assigned during Sprint Planning.
- **Parent Epic:** Each Issue is linked to its parent Epic after creation.
- **Child Tasks:** Optional. Create child Tasks for granular work (e.g., frontend and backend subtasks).
- **Status Label:** All new Issues start with `status::todo`. It is updated as work progresses.
- **Cross-Repository Stories:** Stories that affect both `api` and `client` have both `repo::api` and `repo::client` labels. The Issue is created in the primary repository, and the secondary repository is referenced in the description.
- **Bulk Creation:** GitLab does not support bulk Issue creation via the UI. The team creates Issues manually following this document, or uses the GitLab API if automation is desired.

## References
- [Artifacts/User-Stories](Artifacts/User-Stories)
- [Artifacts/Epics](Artifacts/Epics)
- [Artifacts/Product-Backlog](Artifacts/Product-Backlog)
- [Methodology/Labels](Methodology/Labels)
- [Methodology/Epics-and-Milestones](Methodology/Epics-and-Milestones)
- [Methodology/Boards](Methodology/Boards)
- [Project/Definition-of-Ready](Project/Definition-of-Ready)
- [Project/Definition-of-Done](Project/Definition-of-Done)