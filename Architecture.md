# Architecture

PantryPal is a React application backed by a single Spring Boot service and a relational database. Spring Boot serves both the built frontend and the `/api` endpoints.

```mermaid
flowchart TB
    User["Browser user"]

    subgraph Browser["React + TypeScript"]
        Pages["Dashboard, Inventory, Shopping Lists, Account"]
        Cache["Generated API client + React Query"]
        Bell["Notification bell"]
        Stream["SSE connection"]
        Pages --> Cache
        Bell --> Cache
        Stream -->|"Refresh signals"| Cache
    end

    subgraph Service["Spring Boot"]
        Routes["REST controllers"]
        Auth["Email OTP, sessions and CSRF"]
        Pantry["PantryService transactions and validation"]
        Notify["After-commit notification events"]
        Mail["SMTP delivery"]
        Repo["Parameterized JDBC repository"]
        Routes --> Auth
        Routes --> Pantry
        Auth --> Repo
        Pantry --> Repo
        Pantry -. "Committed change" .-> Notify
    end

    DB[("H2 locally or PostgreSQL")]
    SMTP["Mailpit locally / Brevo when configured"]

    User --> Pages
    Cache -->|"HTTPS / JSON"| Routes
    Notify -->|"SSE signal"| Stream
    Repo --> DB
    Auth --> Mail --> SMTP
```

## Responsibilities

### Browser

- Renders the user experience.
- Uses the generated API client and React Query.
- Keeps a short-lived cache, not the authoritative pantry state.
- Refreshes data after confirmed writes and after SSE signals.
- Polls current suggestions so alerts recover after a missed signal or restart.

### Spring Boot

- Authenticates email-code sessions and enforces CSRF protection.
- Validates inventory and shopping-list changes.
- Scopes pantry data to the signed-in account.
- Runs stock adjustments, Undo and purchase completion transactionally.
- Publishes refresh signals only after a successful commit.
- Sends OTP and feedback email without storing message bodies in the pantry database.

### Database

- Stores accounts, server sessions, pantry items, shopping lists, adjustments and email challenges.
- Uses Flyway migrations for schema changes.
- Runs as file-backed H2 for the default local profile and PostgreSQL for staging/production-style environments.

## Contracts and boundaries

- [OpenAPI](https://github.com/chankiahuja/pantry-pal/blob/GS-134/lib/api-spec/openapi.yaml) defines the REST contract and generates TypeScript clients. Spring controllers are implemented separately.
- The active backend is `backend/`. Historical Express/Drizzle packages are reference material, not a second runtime.
- SSE notifications are process-local refresh signals, not a durable message queue. Current alert content is reconstructed from inventory.
- Household sharing is planned separately. Current ownership is per account.

For the detailed component and transaction diagrams, see the versioned [architecture document](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/ARCHITECTURE.md).

