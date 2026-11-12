# Notifications and Priorities

PantryPal alerts are derived from current inventory. They are not stored as a durable inbox. The notification bell reads `/api/suggestions`, polls periodically, and refreshes after SSE signals.

## Condition rules

| Condition | Rule |
|---|---|
| Expired | Positive quantity and expiry date before today in UTC |
| Out of Stock | Quantity equals zero |
| Low Stock | Positive quantity at or below the minimum threshold |
| Expiring Soon | Expiry date is today through seven days ahead, inclusive |
| In good shape | None of the attention conditions apply |

## Current behaviour

The current implementation does not treat every surface the same when conditions overlap:

- The Dashboard category summary evaluates stock and expiry independently. One item can contribute to both **Low** and **Expiring**, while counting once in the category’s total attention items.
- The notification suggestion chooses **Out of Stock**, then **Low Stock**, then **Expiring Soon**. An already-expired condition is added separately.
- The Inventory card shows **Expiring Soon** only when the item is not low or out of stock. An expired badge can appear alongside Low Stock.

That means a low-stock item expiring in two days is counted as both on the Dashboard, but its bell notification and Inventory badge currently show Low Stock rather than Expiring Soon.

### Example: Milk

Assume today is 12 November 2026:

| Field | Value |
|---|---|
| Quantity | 1.5 L |
| Minimum | 1.5 L |
| Expiry | 14 November 2026 |

Current result:

- Notification bell: **Low Stock** — `1.5 L left (minimum is 1.5)`
- Dashboard Dairy summary: **Low +1** and **Expiring +1**
- Inventory card: **Low Stock**, with the expiry date displayed

## Target priority model

[Issue #175](https://github.com/chankiahuja/pantry-pal/issues/175) tracks the planned correction. It is not implemented yet.

```mermaid
flowchart TD
    Item["Evaluate one inventory item"] --> Positive{"Quantity > 0?"}
    Positive -->|No| Out["Primary: Out of Stock"]
    Positive -->|Yes| Past{"Expiry before today?"}
    Past -->|Yes| Expired["Primary: Expired"]
    Past -->|No| Soon{"Expiry within 7 days?"}
    Soon -->|Yes| Expiring["Primary: Expiring Soon"]
    Soon -->|No| Low{"Quantity <= minimum?"}
    Low -->|Yes| LowState["Primary: Low Stock"]
    Low -->|No| Healthy["In good shape"]

    Expired -.-> Secondary["Retain Low Stock as secondary context when applicable"]
    Expiring -.-> Secondary
```

Planned presentation priority:

1. Expired
2. Out of Stock
3. Expiring Soon
4. Low Stock
5. In good shape

Priority decides the main message; it should not erase a second valid condition. The target for the Milk example is an **Expiring Soon** primary status with **Low Stock** as secondary context, and one combined notification rather than confusing duplicates.

## Shopping-list boundary

Alert presentation and shopping eligibility are different decisions:

- Expiry-only items do not create shopping rows.
- Low/out-of-stock eligibility must still be evaluated independently.
- The planned combined state will warn when low stock is also expiring and allow the user to exclude or adjust the proposed purchase.

For the shipped expired-alert behaviour, see [GS-113-EXPIRED-ALERTS.md](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/GS-113-EXPIRED-ALERTS.md).

