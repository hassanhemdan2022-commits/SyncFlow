# SyncFlow

**Inventory and invoice synchronization for an online store and an accounting system**

[Open the interactive demo](https://hassanhemdan2022-commits.github.io/SyncFlow/) · Arabic interface · Sample data

What happens when a sale succeeds but the accounting system is offline? SyncFlow records the stock movement immediately, queues the invoice, and retries delivery. Replaying a completed event leaves the original invoice and stock balance intact.

This public repository hosts a browser simulation. Refreshing the page resets the demo. The Python backend runs separately in a local environment, and its source is private.

## Try a failed sync in under a minute

1. Open **الاتصالات** and select **محاكاة انقطاع الاتصال** to pause accounting writes.
2. Go to **المتجر** and sell one AirPods Pro unit.
3. Open **المنتجات**. Store inventory drops from 28 to 27 while accounting still shows 28.
4. In **الاتصالات**, select **استعادة الاتصال**. Both balances now show 27.
5. Open **المحاسبة والفواتير**. Check the new EGP 5,000 invoice. Trigger **مزامنة الآن** again and check that the invoice appears only once.

## Backend design

The local implementation runs three FastAPI services on separate loopback ports, each with its own SQLite database.

```mermaid
flowchart TD
    A["Store receives a sale"] --> B["Save stock change and event together"]
    B --> C["Send signed webhook to SyncFlow"]
    C --> D["Queue event by ID"]
    D --> E{"Ledger response"}
    E -->|Accepted or already recorded| F["Mark as synced"]
    E -->|Unavailable| G["Schedule retry"]
    G --> D
```

| Engineering concern | Implementation |
| --- | --- |
| Concurrent sales | A write transaction checks available stock before committing a sale. |
| Duplicate requests | The store checks the request token. The ledger checks the event ID and payload. |
| Interrupted delivery | A persistent outbox and ordered queue preserve pending work across restarts. |
| Returns | A credit note references the original sale and restores the units once. |

**Trade-off** — Processing movements in order keeps balances consistent. A failed entry delays later entries until the issue is resolved.

## Local integration tests

These results come from the Python test suite using HTTP requests and temporary databases.

| Test | Observed result |
| --- | --- |
| Six concurrent submissions with the same request token | One sale and one invoice |
| Two orders competing for the last available units | One accepted, one rejected |
| Restart with accounting writes disabled | Pending movement recovered and posted after reconnection |
| Replay after a lost acknowledgment | No duplicate invoice or stock change |

**Backend** · Python, FastAPI, SQLite, HTTPX, REST APIs, HMAC-signed webhooks  
**Public demo** · HTML, CSS, JavaScript, GitHub Pages

The store and accounting services use sample data. The project does not connect to live merchant accounts or process real payments.
