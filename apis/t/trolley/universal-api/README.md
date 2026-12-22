# <img src="https://images.mindcloud.co/apps/icons/unnamed-13_1774901445247.png" alt="Trolley logo" width="28" height="28"> Trolley: Universal API

Trolley payout and invoice management API integration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/trolley/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://trolley.com
- **Vendor API docs:** https://developers.trolley.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Recipients](actions/list-recipients.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trolley/actions/list-recipients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Balances](actions/list-balances.md) | read | Retrieves all account balances from Trolley. |
| [List PayPal Account Balances](actions/list-pay-pal-account-balances.md) | read | Retrieves PayPal account balances from Trolley. |
| [List Trolley Account Balances](actions/list-trolley-account-balances.md) | read | Retrieves Trolley account balances from Trolley. |

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Country](actions/get-country.md) | read | Retrieves a country from Trolley by country code. |

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [List Recipient Logs](actions/list-recipient-logs.md) | read | Retrieves logs for a recipient from Trolley. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipient](actions/create-recipient.md) | create | Creates a new recipient in Trolley. |
| [Delete Recipient](actions/delete-recipient.md) | delete | Deletes an existing recipient from Trolley. |
| [Get Recipient](actions/get-recipient.md) | read | Retrieves a single recipient from Trolley. |
| [List Recipients](actions/list-recipients.md) | read | Retrieves all recipient records from Trolley. |
| [Search Recipients](actions/search-recipients.md) | read | Finds recipients in Trolley using search filters. |
| [Update Recipient](actions/update-recipient.md) | update | Updates an existing recipient in Trolley. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Trolley. |
| [Create Invoice Lines](actions/create-invoice-lines.md) | create | Creates new invoice lines in Trolley. |
| [Delete Invoice](actions/delete-invoice.md) | delete | Deletes an existing invoice from Trolley. |
| [Delete Invoice Lines](actions/delete-invoice-lines.md) | delete | Deletes existing invoice lines from Trolley. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves a single invoice from Trolley. |
| [Search Invoices](actions/search-invoices.md) | read | Finds invoices in Trolley using search filters. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in Trolley. |
| [Update Invoice Lines](actions/update-invoice-lines.md) | update | Updates existing invoice lines in Trolley. |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipient Account](actions/create-recipient-account.md) | create | Creates a new recipient payment account in Trolley. |
| [Delete Recipient Account](actions/delete-recipient-account.md) | delete | Deletes a recipient payment account from Trolley. |
| [Get Recipient Account](actions/get-recipient-account.md) | read | Retrieves a recipient payment account from Trolley. |
| [List Recipient Accounts](actions/list-recipient-accounts.md) | read | Retrieves recipient payment accounts from Trolley. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipient Offline Payment](actions/create-recipient-offline-payment.md) | create | Creates an offline payment for a recipient in Trolley. |
| [Delete Recipient Offline Payment](actions/delete-recipient-offline-payment.md) | delete | Deletes a recipient offline payment from Trolley. |
| [List Batches](actions/list-batches.md) | read | Retrieves all payment batches from Trolley. |
| [List Offline Payments](actions/list-offline-payments.md) | read | Retrieves all offline payments from Trolley. |
| [List Recipient Offline Payments](actions/list-recipient-offline-payments.md) | read | Retrieves offline payments for a recipient from Trolley. |
| [List Recipient Payments](actions/list-recipient-payments.md) | read | Retrieves payments for a recipient from Trolley. |
| [Search Invoice Payments](actions/search-invoice-payments.md) | read | Finds invoice payments in Trolley using search filters. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recipient Verifications](actions/get-recipient-verifications.md) | read | Retrieves recipient verification results from Trolley. |
| [List Verifications](actions/list-verifications.md) | read | Retrieves all verification records from Trolley. |

