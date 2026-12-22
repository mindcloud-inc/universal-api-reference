# <img src="https://images.mindcloud.co/apps/icons/images-27_1776872536807.png" alt="Modern Treasury logo" width="28" height="28"> Modern Treasury: Universal API

Modern Treasury provides treasury and payment operations APIs for accounts, counterparties, payment orders, ledgers, reconciliations, documents, events, and related financial workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/modernTreasury/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.moderntreasury.com
- **Vendor API docs:** https://docs.moderntreasury.com/platform/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Internal Accounts](actions/list-internal-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-internal-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Account Collection Flow

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Collection Flows](actions/list-account-collection-flows.md) | read | Retrieves account collection flows from Modern Treasury. |

### Bulk Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Bulk Requests](actions/list-bulk-requests.md) | read | Retrieves bulk requests from Modern Treasury. |

### Bulk Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Bulk Results](actions/list-bulk-results.md) | read | Retrieves bulk results from Modern Treasury. |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [List Connections](actions/list-connections.md) | read | Retrieves connections from Modern Treasury. |

### Connection Legal Entity

| Action | Operation | Description |
| --- | --- | --- |
| [List Connection Legal Entities](actions/list-connection-legal-entities.md) | read | Retrieves connection legal entities from Modern Treasury. |

### Counterparty

| Action | Operation | Description |
| --- | --- | --- |
| [List Counterparties](actions/list-counterparties.md) | read | Retrieves counterparties from Modern Treasury. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Modern Treasury. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves events from Modern Treasury. |

### Expected Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Expected Payments](actions/list-expected-payments.md) | read | Retrieves expected payments from Modern Treasury. |

### External Account

| Action | Operation | Description |
| --- | --- | --- |
| [List External Accounts](actions/list-external-accounts.md) | read | Retrieves external accounts from Modern Treasury. |

### Foreign Exchange Quote

| Action | Operation | Description |
| --- | --- | --- |
| [List Foreign Exchange Quotes](actions/list-foreign-exchange-quotes.md) | read |  |

### Incoming Payment Detail

| Action | Operation | Description |
| --- | --- | --- |
| [List Incoming Payment Details](actions/list-incoming-payment-details.md) | read | Retrieves incoming payment details from Modern Treasury. |

### Internal Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Internal Accounts](actions/list-internal-accounts.md) | read | Retrieves internal accounts from Modern Treasury. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Modern Treasury. |

### Ledger

| Action | Operation | Description |
| --- | --- | --- |
| [List Ledgers](actions/list-ledgers.md) | read | Retrieves ledgers from Modern Treasury. |

### Ledger Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Ledger Accounts](actions/list-ledger-accounts.md) | read | Retrieves ledger accounts from Modern Treasury. |

### Ledger Account Balance Monitor

| Action | Operation | Description |
| --- | --- | --- |
| [List Ledger Account Balance Monitors](actions/list-ledger-account-balance-monitors.md) | read | Retrieves ledger account balance monitors from Modern Treasury. |

### Ledger Account Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Ledger Account Categories](actions/list-ledger-account-categories.md) | read | Retrieves ledger account categories from Modern Treasury. |

### Ledger Account Settlement

| Action | Operation | Description |
| --- | --- | --- |
| [List Ledger Account Settlements](actions/list-ledger-account-settlements.md) | read | Retrieves ledger account settlements from Modern Treasury. |

### Ledger Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Ledger Entries](actions/list-ledger-entries.md) | read | Retrieves ledger entries from Modern Treasury. |

### Ledger Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Ledger Transactions](actions/list-ledger-transactions.md) | read | Retrieves ledger transactions from Modern Treasury. |

### Legal Entity

| Action | Operation | Description |
| --- | --- | --- |
| [List Legal Entities](actions/list-legal-entities.md) | read | Retrieves legal entities from Modern Treasury. |

### Payment Action

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Actions](actions/list-payment-actions.md) | read | Retrieves payment actions from Modern Treasury. |

### Payment Flow

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Flows](actions/list-payment-flows.md) | read | Retrieves payment flows from Modern Treasury. |

### Payment Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Orders](actions/list-payment-orders.md) | read | Retrieves payment orders from Modern Treasury. |

### Payment Reference

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment References](actions/list-payment-references.md) | read | Retrieves payment references from Modern Treasury. |

### Return

| Action | Operation | Description |
| --- | --- | --- |
| [List Returns](actions/list-returns.md) | read | Retrieves returns from Modern Treasury. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions from Modern Treasury. |

### Transaction Line Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Transaction Line Items](actions/list-transaction-line-items.md) | read | Retrieves transaction line items from Modern Treasury. |

### Virtual Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Virtual Accounts](actions/list-virtual-accounts.md) | read | Retrieves virtual accounts from Modern Treasury. |

