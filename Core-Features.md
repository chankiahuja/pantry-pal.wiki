# Core Features

## Inventory

An inventory item records a name, category, quantity, unit, minimum threshold, optional expiry date and optional notes.

Users can:

- Add, edit and delete items.
- Search and filter by category or attention state.
- Consume or restock a quantity in the item’s unit.
- See current stock, minimum stock and expiry information on the card.
- Use common units or enter a valid textual custom unit.

Numeric-looking unit values are rejected because they make quantities ambiguous. For example, `2 packs` is clear; `2 2` is not.

## Consume, restock and Undo

Stock changes use an idempotency key and a database transaction. A safe retry cannot apply the same adjustment twice.

```mermaid
sequenceDiagram
    actor User
    participant UI as Browser
    participant API as Spring service
    participant DB as Database

    User->>UI: Consume or restock
    UI->>API: Submit amount + idempotency key
    API->>DB: Lock item and validate
    alt New valid adjustment
        API->>DB: Update quantity and save adjustment
        DB-->>API: Commit
        API-->>UI: Confirmed inventory + Undo option
    else Identical retry
        API->>DB: Read existing result
        API-->>UI: Current inventory; no duplicate write
    else Invalid or conflicting request
        API-->>UI: Clear error; stock unchanged
    end
```

Undo is available for five minutes when no later inventory write has changed the item. It restores the recorded previous quantity once; repeating Undo does not apply it twice.

Detailed verification lives in [ADJUSTMENT-WORKFLOW-TESTS.md](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/ADJUSTMENT-WORKFLOW-TESTS.md).

## Shopping lists

- Low-stock and out-of-stock items can be reviewed before a list is created.
- The user can adjust quantities or exclude proposed rows.
- Manual shopping items do not have to link to inventory.
- Completing a purchase restocks only linked, purchased rows.
- Repeating completion does not restock the same row twice.
- Expiry-only reminders do not create purchases.

## Dashboard and attention

The dashboard summarises:

- Expired items
- Out-of-stock items
- Low-stock items
- Items expiring within seven days

Category totals count an item once as needing attention while individual metrics can show more than one applicable condition. See [[Notifications and Priorities]] for the current overlap rules and the planned improvement.

## Contact and feedback

The public Contact & Feedback page and signed-in feedback entry use the same protected backend endpoint. Submissions are validated, rate-limited and sent to the configured support mailbox.

Message bodies are not stored in the application database or written to application logs. A successful application response means the SMTP transport accepted the message; provider delivery and mailbox receipt are separate checks.

## Account deletion

Account deletion requires fresh email verification. It removes active account-owned application data transactionally and revokes sessions. Mail-provider, mailbox and backup copies have separate retention and recovery procedures; active-database deletion must not be described as instantly erasing every external copy.

