---
title: Use-Cases
---
# Use Cases

## Status
Approved by the team on 2026-10-04.

## Actors
- **Buyer:** A registered user who browses products, makes purchases, rates sellers and products, and communicates with sellers.
- **Seller:** A registered user approved by an administrator who publishes products, manages a store, and handles orders.
- **Administrator:** An internal user who approves seller applications, views reports, and manages the system.
- **Supabase Auth:** External identity provider that authenticates users and issues JWTs. Not a human actor but participates in authentication use cases.

## Actor Generalization

A registered user can be a Buyer by default. A Buyer can apply to become a Seller. A Seller inherits all Buyer capabilities. An Administrator is an internal role with elevated privileges.

```mermaid
graph TD
    User[Registered User]
    Buyer[Buyer]
    Seller[Seller]
    Admin[Administrator]

    User --> Buyer
    Buyer --> Seller
    User --> Admin
```

## Use Case Diagram

```mermaid
graph LR
    Buyer((Buyer))
    Seller((Seller))
    Admin((Administrator))
    Supabase((Supabase Auth))

    subgraph Authentication
        UC01[Register]
        UC02[Login]
        UC11[Social Login]
    end

    subgraph Catalog
        UC03[Browse Catalog]
        UC04[Search Product]
        UC05[View Product Detail]
    end

    subgraph Purchase
        UC06[Add to Cart]
        UC07[Checkout]
        UC08[View Orders]
    end

    subgraph Interaction
        UC09[Rate Seller or Product]
        UC10[Communicate about Product]
    end

    subgraph SellerManagement
        UC12[Apply as Seller]
        UC13[Manage Store]
        UC14[Publish Product]
        UC15[Unpublish Product]
        UC16[Manage Orders]
    end

    subgraph Administration
        UC17[Approve Seller]
        UC18[View Reports]
        UC19[Manage System]
    end

    Buyer --> UC01
    Buyer --> UC02
    Buyer --> UC11
    Buyer --> UC03
    Buyer --> UC04
    Buyer --> UC05
    Buyer --> UC06
    Buyer --> UC07
    Buyer --> UC08
    Buyer --> UC09
    Buyer --> UC10

    Seller --> UC12
    Seller --> UC13
    Seller --> UC14
    Seller --> UC15
    Seller --> UC16
    Seller --> UC10

    Admin --> UC17
    Admin --> UC18
    Admin --> UC19

    UC01 --> Supabase
    UC02 --> Supabase
    UC11 --> Supabase
```

## Use Case Index

| ID | Use Case | Primary Actor | Priority |
|----|----------|---------------|----------|
| BU-01 | Register | Buyer | Must |
| BU-02 | Login | Buyer | Must |
| BU-03 | Browse Catalog | Buyer | Must |
| BU-04 | Search Product | Buyer | Must |
| BU-05 | View Product Detail | Buyer | Must |
| BU-06 | Add to Cart | Buyer | Must |
| BU-07 | Checkout | Buyer | Must |
| BU-08 | View Orders | Buyer | Must |
| BU-09 | Rate Seller or Product | Buyer | Should |
| BU-10 | Communicate about Product | Buyer, Seller | Should |
| BU-11 | Social Login | Buyer | Could |
| SE-01 | Register | Seller | Must |
| SE-02 | Login | Seller | Must |
| SE-03 | Apply as Seller | Buyer | Must |
| SE-04 | Manage Store | Seller | Must |
| SE-05 | Publish Product | Seller | Must |
| SE-06 | Unpublish Product | Seller | Must |
| SE-07 | Manage Orders | Seller | Must |
| SE-08 | Communicate about Product | Seller | Should |
| AD-01 | Login | Administrator | Must |
| AD-02 | Approve Seller | Administrator | Must |
| AD-03 | View Reports | Administrator | Should |
| AD-04 | Manage System | Administrator | Should |

## Detailed Use Cases

### BU-01: Register

- **Actor:** Buyer
- **Preconditions:** The user is not authenticated.
- **Postconditions:** A new user account is created in Supabase Auth. A `profiles` record is created with the `buyer` role. The user is authenticated and redirected to the home page.
- **Main Flow:**
  1. The user navigates to the registration page.
  2. The user enters email, password, username, and full name.
  3. The frontend validates input.
  4. The frontend calls Supabase Auth `signUp`.
  5. Supabase Auth creates the user and returns a JWT.
  6. The frontend calls `POST /v1/auth/register` with the JWT to create the profile.
  7. The backend creates the `profiles` record and assigns the `buyer` role.
  8. The frontend stores the session and redirects to the home page.
- **Alternative Flows:**
  - 3a. Validation fails: the frontend displays field-level errors.
  - 5a. Email already registered: Supabase Auth returns an error; the frontend displays a message.
  - 7a. Profile creation fails: the frontend displays an error and logs the issue.

### BU-02: Login

- **Actor:** Buyer
- **Preconditions:** The user has a registered account.
- **Postconditions:** The user is authenticated and has a valid JWT.
- **Main Flow:**
  1. The user navigates to the login page.
  2. The user enters email and password.
  3. The frontend calls Supabase Auth `signInWithPassword`.
  4. Supabase Auth verifies credentials and returns a JWT.
  5. The frontend stores the session and redirects to the home page.
- **Alternative Flows:**
  - 4a. Invalid credentials: Supabase Auth returns an error; the frontend displays a message.
  - 4b. Email not confirmed: Supabase Auth returns an error; the frontend prompts the user to confirm their email.

### BU-03: Browse Catalog

- **Actor:** Buyer
- **Preconditions:** None. The catalog is publicly accessible.
- **Postconditions:** The user sees a paginated list of published products.
- **Main Flow:**
  1. The user navigates to the catalog page.
  2. The frontend calls `GET /v1/products?page=1&per_page=20`.
  3. The backend returns published products with pagination metadata.
  4. The frontend renders the product grid.
- **Alternative Flows:**
  - 3a. No products: the frontend displays an empty state.

### BU-04: Search Product

- **Actor:** Buyer
- **Preconditions:** None.
- **Postconditions:** The user sees products matching the search criteria.
- **Main Flow:**
  1. The user enters a search term and optional filters (category, price range).
  2. The frontend calls `GET /v1/products?search=term&category_id=uuid&min_price=100&max_price=500`.
  3. The backend returns matching products.
  4. The frontend renders the results.
- **Alternative Flows:**
  - 3a. No matches: the frontend displays a "no results" message.

### BU-05: View Product Detail

- **Actor:** Buyer
- **Preconditions:** The product exists and is published.
- **Postconditions:** The user sees the product detail page with name, description, price, stock, seller, category, attributes, and ratings.
- **Main Flow:**
  1. The user clicks a product in the catalog.
  2. The frontend calls `GET /v1/products/:id`.
  3. The backend returns the product detail.
  4. The frontend renders the detail page.
- **Alternative Flows:**
  - 3a. Product not found or unpublished: the backend returns 404; the frontend displays a not-found page.

### BU-06: Add to Cart

- **Actor:** Buyer
- **Preconditions:** The user is authenticated. The product is published and in stock.
- **Postconditions:** The cart contains the product with the specified quantity.
- **Main Flow:**
  1. The user clicks "Add to cart" on a product.
  2. The frontend calls `POST /v1/cart/items` with `product_id` and `quantity`.
  3. The backend validates stock and inserts or updates the `cart_items` record.
  4. The backend returns the updated cart.
  5. The frontend updates the cart indicator.
- **Alternative Flows:**
  - 3a. Insufficient stock: the backend returns 422; the frontend displays a message.
  - 3b. Product already in cart: the backend updates the quantity.

### BU-07: Checkout

- **Actor:** Buyer
- **Preconditions:** The user is authenticated. The cart is not empty. All products are in stock.
- **Postconditions:** An order is created with order items. Inventory is decremented. A payment record is created. The cart is cleared. An `OrderPlaced` event is published to RabbitMQ.
- **Main Flow:**
  1. The user navigates to checkout.
  2. The user reviews the cart and confirms.
  3. The frontend calls `POST /v1/orders`.
  4. The backend begins a database transaction.
  5. The backend creates the `orders` record.
  6. The backend creates `order_items` for each cart item.
  7. The backend decrements product stock.
  8. The backend creates a `payments` record with status `pending`.
  9. The backend commits the transaction.
  10. The backend publishes an `OrderPlaced` event to RabbitMQ.
  11. The backend clears the cart.
  12. The frontend redirects to the order confirmation page.
- **Alternative Flows:**
  - 7a. Insufficient stock: the transaction rolls back; the backend returns 422; the frontend displays a message.
  - 9a. Transaction fails: rollback; the backend returns 500; the frontend displays an error.
  - 10a. RabbitMQ publish fails: the order is still created; the event is retried or logged.

### BU-08: View Orders

- **Actor:** Buyer
- **Preconditions:** The user is authenticated.
- **Postconditions:** The user sees a paginated list of their orders.
- **Main Flow:**
  1. The user navigates to the orders page.
  2. The frontend calls `GET /v1/orders`.
  3. The backend returns the user's orders (enforced by RLS).
  4. The frontend renders the order list.
- **Alternative Flows:**
  - 3a. No orders: the frontend displays an empty state.

### BU-09: Rate Seller or Product

- **Actor:** Buyer
- **Preconditions:** The user is authenticated. The user has previously purchased the product from the seller. The order status is `delivered`.
- **Postconditions:** A rating record is created.
- **Main Flow:**
  1. The user navigates to a delivered order or product page.
  2. The user selects a rating (1-5) and optional comment.
  3. The frontend calls `POST /v1/ratings` with `product_id` or `seller_id`, `rating`, and `comment`.
  4. The backend validates that the buyer purchased the product.
  5. The backend inserts the rating.
  6. The frontend displays a confirmation.
- **Alternative Flows:**
  - 4a. No purchase found: the backend returns 403; the frontend displays a message.
  - 4b. Rating already exists: the backend returns 409; the frontend displays a message.

### BU-10: Communicate about Product

- **Actor:** Buyer, Seller
- **Preconditions:** The user is authenticated.
- **Postconditions:** A conversation is created or reused. A message is sent.
- **Main Flow:**
  1. The buyer clicks "Contact seller" on a product page.
  2. The frontend calls `POST /v1/conversations` with `seller_id` and `product_id`.
  3. The backend creates or returns the existing conversation.
  4. The buyer sends a message via `POST /v1/conversations/:id/messages`.
  5. The backend stores the message.
  6. The seller receives a notification.
  7. The seller replies via the same endpoint.
- **Alternative Flows:**
  - 3a. Conversation already exists: the backend returns the existing one.
  - 5a. Message fails validation: the backend returns 400.

### BU-11: Social Login

- **Actor:** Buyer
- **Preconditions:** The social provider is configured in Supabase Auth.
- **Postconditions:** The user is authenticated with a JWT.
- **Main Flow:**
  1. The user clicks a social login button (e.g., Google, GitHub).
  2. The frontend calls Supabase Auth `signInWithOAuth`.
  3. Supabase redirects to the provider.
  4. The user authorizes the application.
  5. Supabase redirects back with a session.
  6. The frontend stores the session and redirects to the home page.
- **Alternative Flows:**
  - 4a. User denies authorization: Supabase returns an error; the frontend displays a message.

### SE-01: Register

- **Actor:** Seller
- **Preconditions:** The user is not authenticated.
- **Postconditions:** A new user account is created. The `buyer` role is assigned by default.
- **Main Flow:** Same as BU-01.
- **Notes:** After registration, the user must apply as a seller (SE-03) to gain seller capabilities.

### SE-02: Login

- **Actor:** Seller
- **Preconditions:** The user has a registered account.
- **Postconditions:** The user is authenticated with a JWT.
- **Main Flow:** Same as BU-02.

### SE-03: Apply as Seller

- **Actor:** Buyer (registered user)
- **Preconditions:** The user is authenticated and has the `buyer` role. No pending application exists.
- **Postconditions:** A `seller_applications` record is created with status `pending`.
- **Main Flow:**
  1. The user navigates to the seller application page.
  2. The user fills in the application form (business name, description, contact info).
  3. The frontend calls `POST /v1/seller-applications`.
  4. The backend validates and inserts the application.
  5. The backend returns the application with status `pending`.
  6. The frontend displays a confirmation.
- **Alternative Flows:**
  - 4a. Pending application already exists: the backend returns 409; the frontend displays a message.
  - 4b. Validation fails: the backend returns 400.

### SE-04: Manage Store

- **Actor:** Seller
- **Preconditions:** The user is authenticated and has the `seller` role.
- **Postconditions:** The seller's store page reflects the current state of products and settings.
- **Main Flow:**
  1. The seller navigates to the store dashboard.
  2. The frontend calls `GET /v1/seller/products` and `GET /v1/profiles/me`.
  3. The backend returns the seller's products and profile.
  4. The seller can edit profile, view orders, and manage products.
- **Alternative Flows:**
  - 3a. No products: the frontend displays an empty state with a call to action.

### SE-05: Publish Product

- **Actor:** Seller
- **Preconditions:** The user is authenticated and has the `seller` role.
- **Postconditions:** A product is created with state `published`.
- **Main Flow:**
  1. The seller navigates to "Create product".
  2. The seller fills in name, description, price, stock, category, and attributes.
  3. The frontend calls `POST /v1/products`.
  4. The backend validates and inserts the product with state `draft`.
  5. The frontend calls `PATCH /v1/products/:id/publish`.
  6. The backend sets state to `published`.
  7. The frontend displays a confirmation.
- **Alternative Flows:**
  - 4a. Validation fails: the backend returns 400.
  - 6a. Product not owned by seller: RLS denies; backend returns 403.

### SE-06: Unpublish Product

- **Actor:** Seller
- **Preconditions:** The user is authenticated and has the `seller` role. The product belongs to the seller.
- **Postconditions:** The product state is `unpublished`. It no longer appears in the public catalog.
- **Main Flow:**
  1. The seller clicks "Unpublish" on a product.
  2. The frontend calls `PATCH /v1/products/:id/unpublish`.
  3. The backend sets state to `unpublished`.
  4. The frontend updates the product list.
- **Alternative Flows:**
  - 3a. Product not owned by seller: RLS denies; backend returns 403.

### SE-07: Manage Orders

- **Actor:** Seller
- **Preconditions:** The user is authenticated and has the `seller` role. Orders exist for the seller's products.
- **Postconditions:** The order status is updated.
- **Main Flow:**
  1. The seller navigates to the orders dashboard.
  2. The frontend calls `GET /v1/orders` (filtered by seller).
  3. The backend returns orders containing the seller's products (enforced by RLS).
  4. The seller updates the order status via `PATCH /v1/orders/:id/status`.
  5. The backend updates the status.
  6. The frontend refreshes the list.
- **Alternative Flows:**
  - 5a. Invalid status transition: the backend returns 422.
  - 5b. Order not related to seller: RLS denies; backend returns 403.

### SE-08: Communicate about Product

- **Actor:** Seller
- **Preconditions:** The user is authenticated and has the `seller` role. A conversation exists.
- **Postconditions:** A message is sent.
- **Main Flow:** Same as BU-10, but from the seller's perspective.
- **Notes:** The seller can only reply to conversations where they are a participant.

### AD-01: Login

- **Actor:** Administrator
- **Preconditions:** The user has an account with the `admin` role.
- **Postconditions:** The administrator is authenticated with a JWT.
- **Main Flow:** Same as BU-02.
- **Alternative Flows:**
  - 4a. User does not have the `admin` role: the frontend redirects to the home page.

### AD-02: Approve Seller

- **Actor:** Administrator
- **Preconditions:** The administrator is authenticated. A `seller_applications` record exists with status `pending`.
- **Postconditions:** The application status is `approved` or `rejected`. If approved, the `seller` role is assigned to the applicant.
- **Main Flow:**
  1. The administrator navigates to the seller applications page.
  2. The frontend calls `GET /v1/admin/seller-applications`.
  3. The backend returns pending applications (enforced by RLS for admin).
  4. The administrator reviews an application.
  5. The administrator clicks "Approve" or "Reject".
  6. The frontend calls `PATCH /v1/admin/seller-applications/:id` with the decision.
  7. The backend updates the application status.
  8. If approved, the backend assigns the `seller` role.
  9. The backend publishes a `SellerApproved` or `SellerRejected` event to RabbitMQ.
  10. The frontend displays a confirmation.
- **Alternative Flows:**
  - 7a. Application not found: the backend returns 404.
  - 7b. Application already reviewed: the backend returns 409.

### AD-03: View Reports

- **Actor:** Administrator
- **Preconditions:** The administrator is authenticated.
- **Postconditions:** The administrator sees reports and statistics.
- **Main Flow:**
  1. The administrator navigates to the reports page.
  2. The frontend calls `GET /v1/admin/reports/sales`, `GET /v1/admin/reports/users`, and `GET /v1/admin/reports/products`.
  3. The backend returns aggregated data.
  4. The frontend renders charts and tables.
- **Alternative Flows:**
  - 3a. No data: the frontend displays an empty state.

### AD-04: Manage System

- **Actor:** Administrator
- **Preconditions:** The administrator is authenticated.
- **Postconditions:** System settings or categories are updated.
- **Main Flow:**
  1. The administrator navigates to the system management page.
  2. The administrator manages categories (`POST`, `PATCH`, `DELETE /v1/admin/categories`).
  3. The backend validates and applies changes.
  4. The frontend displays a confirmation.
- **Alternative Flows:**
  - 3a. Category in use: the backend returns 409; the frontend displays a message.

## Sequence Diagrams

### Registration and Login

```mermaid
sequenceDiagram
    participant User
    participant SPA
    participant Supabase
    participant API
    participant DB

    User->>SPA: Enter registration data
    SPA->>Supabase: signUp(email, password)
    Supabase-->>SPA: JWT
    SPA->>API: POST /v1/auth/register (JWT)
    API->>DB: Insert profile, assign buyer role
    DB-->>API: Profile created
    API-->>SPA: 201 Created
    SPA-->>User: Redirect to home
```

### Checkout

```mermaid
sequenceDiagram
    participant Buyer
    participant SPA
    participant API
    participant DB
    participant MQ

    Buyer->>SPA: Confirm checkout
    SPA->>API: POST /v1/orders
    API->>DB: BEGIN
    API->>DB: INSERT orders
    API->>DB: INSERT order_items
    API->>DB: UPDATE products stock
    API->>DB: INSERT payments
    API->>DB: COMMIT
    API->>MQ: Publish OrderPlaced
    API->>DB: DELETE cart_items
    API-->>SPA: 201 Created
    SPA-->>Buyer: Order confirmation
```

### Seller Application Approval

```mermaid
sequenceDiagram
    participant Seller
    participant SPA
    participant API
    participant DB
    participant MQ
    participant Admin

    Seller->>SPA: Submit application
    SPA->>API: POST /v1/seller-applications
    API->>DB: INSERT seller_applications
    API-->>SPA: 201 Created
    Admin->>SPA: Review application
    SPA->>API: PATCH /v1/admin/seller-applications/:id
    API->>DB: UPDATE seller_applications status
    API->>DB: INSERT user_roles (seller)
    API->>MQ: Publish SellerApproved
    API-->>SPA: 200 OK
    MQ-->>API: Consume event
    API->>DB: INSERT notifications
```

### Product Rating

```mermaid
sequenceDiagram
    participant Buyer
    participant SPA
    participant API
    participant DB

    Buyer->>SPA: Submit rating
    SPA->>API: POST /v1/ratings
    API->>DB: Verify purchase (order delivered)
    DB-->>API: Purchase verified
    API->>DB: INSERT ratings
    API-->>SPA: 201 Created
    SPA-->>Buyer: Rating submitted
```

### Conversation and Messaging

```mermaid
sequenceDiagram
    participant Buyer
    participant SPA
    participant API
    participant DB
    participant MQ
    participant Seller

    Buyer->>SPA: Contact seller
    SPA->>API: POST /v1/conversations
    API->>DB: INSERT or SELECT conversation
    API-->>SPA: Conversation ID
    SPA->>API: POST /v1/conversations/:id/messages
    API->>DB: INSERT message
    API->>MQ: Publish MessageSent
    API-->>SPA: 201 Created
    MQ-->>API: Consume event
    API->>DB: INSERT notification for seller
    Seller->>SPA: Open conversation
    SPA->>API: GET /v1/conversations/:id/messages
    API->>DB: SELECT messages
    API-->>SPA: Messages
```

## State Diagrams

### Order State

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> confirmed
    pending --> cancelled
    confirmed --> shipped
    confirmed --> cancelled
    shipped --> delivered
    delivered --> [*]
    cancelled --> [*]
```

### Product State

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> published
    draft --> [*]
    published --> unpublished
    unpublished --> published
    unpublished --> [*]
    published --> [*]
```

### Seller Application State

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> approved
    pending --> rejected
    approved --> [*]
    rejected --> [*]
```

## Notes
- Use case priorities follow MoSCoW classification: Must, Should, Could.
- The team approved this document on 2026-10-04.
- Preconditions, postconditions, and alternative flows are documented for each use case.
- Sequence diagrams cover the most critical flows.
- State diagrams cover the most important entity lifecycles.