# <img src="https://images.mindcloud.co/apps/icons/charge-over_1774019596579.png" alt="ChargeOver logo" width="28" height="28"> ChargeOver: Universal API

Manage customers, subscriptions, invoices, payments, and usage billing

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chargeOver/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://chargeover.com/
- **Vendor API docs:** https://developer.chargeover.com/docs/api/chargeover-rest-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeOver/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves detailed contact records from ChargeOver. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves customer contact records from ChargeOver. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves detailed customer records from ChargeOver. |
| [List Customers](actions/list-customers.md) | read | Retrieves customer account records from ChargeOver. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Email Invoice](actions/email-invoice.md) | update | Emails an existing invoice from ChargeOver. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves detailed invoice records from ChargeOver. |
| [Get Invoice PDF](actions/get-invoice-pdf.md) | read | Retrieves an invoice PDF from ChargeOver. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves billing invoice records from ChargeOver. |
| [Void Invoice](actions/void-invoice.md) | update | Voids an existing invoice in ChargeOver. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item](actions/get-item.md) | read | Retrieves detailed item records from ChargeOver. |
| [List Items](actions/list-items.md) | read | Retrieves catalog item records from ChargeOver. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | update | Cancels an existing subscription in ChargeOver. |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves detailed subscription records from ChargeOver. |
| [Invoice Subscription Now](actions/invoice-subscription-now.md) | update | Invoices an existing subscription immediately in ChargeOver. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves billing subscription records from ChargeOver. |
| [Suspend Subscription](actions/suspend-subscription.md) | update | Suspends an existing subscription in ChargeOver. |
| [Uncancel Subscription](actions/uncancel-subscription.md) | update | Reactivates a canceled subscription in ChargeOver. |
| [Unsuspend Subscription](actions/unsuspend-subscription.md) | update | Resumes a suspended subscription in ChargeOver. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Email Receipt](actions/email-receipt.md) | update | Emails a transaction receipt from ChargeOver. |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves detailed transaction records from ChargeOver. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves billing transaction records from ChargeOver. |
| [Void Transaction](actions/void-transaction.md) | update | Voids an existing transaction in ChargeOver. |

### Usage Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Usage Records](actions/list-usage-records.md) | read | Retrieves metered usage records from ChargeOver. |
| [Record Usage](actions/record-usage.md) | create | Creates a new metered usage record in ChargeOver. |

