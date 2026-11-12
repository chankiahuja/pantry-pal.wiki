# Environments and Deployment

PantryPal deliberately separates local development, free staging and planned production.

| Environment | Code / branch | Database | Purpose |
|---|---|---|---|
| Browser demo | Local `dev:mock` | Browser localStorage | UI exploration with sample data; no real authentication |
| Local full stack | Working branch | File-backed H2 by default | Everyday development with Spring Boot |
| Local PostgreSQL | Working branch | Isolated PostgreSQL database/schema | Migration, locking, concurrency and restore checks |
| Staging | `GS-134` | Separate free Render PostgreSQL | Short-lived verification; not durable production storage |
| Production | `main` | Planned separate paid PostgreSQL | Not provisioned until launch controls are reviewed |

```mermaid
flowchart LR
    Work["Feature branch"] --> Review["Review and tests"]
    Review --> StagingBranch["GS-134"]
    StagingBranch --> Staging["Free Render staging"]
    StagingBranch -. "Reviewed release merge" .-> Main["main"]
    Main -. "Manual, approved production provisioning" .-> Production["Separate production resources"]
```

## Local development

The default full-stack command builds React and starts Spring Boot on port 8080 with file-backed H2. Mailpit captures local OTP messages. PostgreSQL and Docker are optional unless the work specifically needs production database behaviour.

See the [README quick start](https://github.com/chankiahuja/pantry-pal/blob/GS-134/README.md#quick-start) and [environment guide](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/ENVIRONMENT.md).

## Staging

The current staging service:

- Uses `GS-134`.
- Runs the Spring `production` profile behind Render HTTPS.
- Uses separate free PostgreSQL 17 resources in Oregon.
- Uses Render’s `onrender.com` hostname.
- Can spin down and has no managed database backups.
- Uses protected Render environment values for SMTP and support configuration.
- Must not hold important or real production data.

Free Render constraints can cause a cold-start session check to time out. The application’s retry screen is expected to preserve a valid session while the service wakes.

## Planned production

Production is designed as a separate Blueprint using `render.production.yaml`:

- Release branch: `main`
- Region: Singapore
- Separate paid web service and PostgreSQL database
- Custom domain: `mypantrypal.in`
- Service auto-deploy disabled
- Blueprint Auto Sync kept disabled in the Render dashboard
- Pre-launch operator gate enabled during validation
- Required SMTP, secure cookies, backups and restore evidence

Merging code into `main` does not itself provision paid resources. Billing begins only when the reviewed production resources are created or activated.

Do not apply the production Blueprint, enter secrets, change DNS or admit pilot users merely because the files exist in the repository. Follow the [production preparation plan](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/GS-141-PRODUCTION-PLAN.md).

