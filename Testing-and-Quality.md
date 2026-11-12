# Testing and Quality

PantryPal combines fast automated checks with environment-specific verification. A green H2 suite is useful, but it does not prove PostgreSQL, Render, SMTP or browser behaviour.

## Main check layers

```mermaid
flowchart TB
    Unit["Unit and component tests"] --> Build["Typecheck and production build"]
    Build --> Backend["Spring integration tests with Flyway"]
    Backend --> PG["Opt-in isolated PostgreSQL checks"]
    PG --> Browser["Browser and responsive verification"]
    Browser --> Staging["Render staging checks"]
    Staging --> Production["Isolated production readiness and recovery checks"]
```

### Frontend

- Unit and interaction tests run with Node, tsx and JSDOM.
- TypeScript typechecking runs independently.
- The production Vite build verifies workspace integration and generated clients.
- Browser checks cover routing, accessibility basics, responsive widths and critical workflows.

### Backend

- Spring tests exercise controllers, authentication, transactions, ownership and recovery guards.
- H2 tests use the real Flyway migrations but are not accepted as proof of PostgreSQL compatibility.
- Opt-in PostgreSQL checks use disposable databases or schemas and must never point at normal staging or production data.

### Environment checks

- Staging verifies HTTPS, secure cookies, PostgreSQL/Flyway startup, real OTP sessions, persistence after web-service restart and SMTP delivery.
- Production readiness additionally requires paid backup coverage, isolated restore validation, deletion reconciliation, DNS/TLS checks and an approved cutover.

## Standard commands

From the repository root:

```text
npx pnpm@10.26.1 --filter @workspace/grocery-app test
npx pnpm@10.26.1 --filter @workspace/grocery-app typecheck
npx pnpm@10.26.1 build
```

From `backend`:

```text
./mvnw test
```

Use `mvnw.cmd` and `npx.cmd` on Windows where appropriate. Record actual results and environmental blockers; do not report a test as passed when it did not run.

## Evidence and safety

- Use disposable accounts and data.
- Never copy OTPs, session values, credentials, email addresses or message bodies into issues or reports.
- Record the branch/revision and the environment used.
- Keep test output and recovery artifacts out of source control.
- Clean up only the exact disposable database/schema created by the test.

See [pilot acceptance results](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/GS-138-ACCEPTANCE-RESULTS.md) and [adjustment workflow verification](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/ADJUSTMENT-WORKFLOW-TESTS.md) for detailed evidence.

