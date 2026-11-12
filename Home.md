# PantryPal Wiki

PantryPal helps a household keep track of everyday stock, spot items that need attention, and turn shortages into a practical shopping list.

This Wiki is the readable guide to the project. The repository remains the source of truth for code, configuration, detailed runbooks, and release evidence. When the Wiki and a versioned repository document differ, follow the repository document for the release you are working with.

## Start here

- [[Architecture]] — how the browser, Spring Boot service, database, mail and notifications fit together
- [[Core Features]] — inventory, stock adjustments, shopping lists, alerts and feedback
- [[Notifications and Priorities]] — current alert rules and the planned combined-priority behaviour
- [[Authentication and Sessions]] — email codes, server-backed sessions, CSRF and logout
- [[Environments and Deployment]] — local, demo, staging and planned production environments
- [[Testing and Quality]] — the main automated and browser checks
- [[Privacy, Backup and Recovery]] — deletion boundaries, backup expectations and recovery safeguards

## Project status

The current tested release line is `GS-134`, deployed to the free Render staging environment. Production is planned from `main` using separate Render resources, secrets and DNS, but that production setup must not be treated as live until the outstanding launch, backup and recovery checks are complete.

Useful repository documents:

- [README](https://github.com/chankiahuja/pantry-pal/blob/GS-134/README.md)
- [Architecture](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/ARCHITECTURE.md)
- [Environment setup](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/ENVIRONMENT.md)
- [Email authentication flow](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/EMAIL-OTP-AUTH-FLOW.md)
- [Production preparation plan](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/GS-141-PRODUCTION-PLAN.md)

## A quick mental model

```mermaid
flowchart LR
    Person["Household user"] --> App["PantryPal web app"]
    App --> Inventory["Inventory and expiry"]
    App --> Shopping["Shopping lists"]
    App --> Alerts["Attention and notifications"]
    App --> Account["Email sign-in and account"]

    Inventory --> Alerts
    Inventory --> Shopping
    Shopping --> Inventory
```

PantryPal is intentionally straightforward: the database holds the durable truth, the API enforces account ownership and validation, and the browser refreshes its view after confirmed changes.

