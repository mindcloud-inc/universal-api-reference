# <img src="https://images.mindcloud.co/apps/icons/favicon-www-zenvoices-com-48x48_1777046164428.png" alt="Zenvoices logo" width="28" height="28"> Zenvoices: Universal API

Zenvoices is an accounts payable and financial operations platform with a public API for administrations, accounts, transactions, inbox documents, master data, and webhook subscriptions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zenvoices/latest
- **Category:** Commerce / Accounting
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zenvoices.com/
- **Vendor API docs:** https://www.zenvoices.com/blog/public-api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Token Login](actions/token-login.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenvoices/actions/token-login/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Token Login](actions/token-login.md) | read | Retrieves an access token from Zenvoices. |

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account By Code](actions/get-account-by-code.md) | read | Retrieves an account from Zenvoices by code. |
| [Get Account By External ID](actions/get-account-by-external-id.md) | read | Retrieves an account from Zenvoices by external ID. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from your Zenvoices workspace. |

### Administration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Administration](actions/get-administration.md) | read | Retrieves an administration from your Zenvoices workspace. |
| [List Administrations](actions/list-administrations.md) | read | Retrieves administrations from your Zenvoices workspace. |

### Cost Centre

| Action | Operation | Description |
| --- | --- | --- |
| [List Cost Centres](actions/list-cost-centres.md) | read | Retrieves cost centres from your Zenvoices workspace. |

### Cost Unit

| Action | Operation | Description |
| --- | --- | --- |
| [List Cost Units](actions/list-cost-units.md) | read | Retrieves cost units from your Zenvoices workspace. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee By Code](actions/get-employee-by-code.md) | read | Retrieves an employee from Zenvoices by code. |
| [List Employees](actions/list-employees.md) | read | Retrieves employees from your Zenvoices workspace. |

### Financial Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Financial Transaction](actions/get-financial-transaction.md) | read | Retrieves a financial transaction from your Zenvoices workspace. |
| [List Financial Transactions](actions/list-financial-transactions.md) | read | Retrieves financial transactions from your Zenvoices workspace. |

### Inbox Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inbox Document](actions/get-inbox-document.md) | read | Retrieves an inbox document from your Zenvoices workspace. |
| [List Inbox Documents](actions/list-inbox-documents.md) | read | Retrieves inbox documents from your Zenvoices workspace. |

### Ledger Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ledger Account By Code](actions/get-ledger-account-by-code.md) | read | Retrieves a ledger account from Zenvoices by code. |
| [List Ledger Accounts](actions/list-ledger-accounts.md) | read | Retrieves ledger accounts from your Zenvoices workspace. |

### Payment Condition

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Conditions](actions/list-payment-conditions.md) | read | Retrieves payment conditions from your Zenvoices workspace. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product By Code](actions/get-product-by-code.md) | read | Retrieves a product from Zenvoices by code. |
| [List Products](actions/list-products.md) | read | Retrieves products from your Zenvoices workspace. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project By Code](actions/get-project-by-code.md) | read | Retrieves a project from Zenvoices by code. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from your Zenvoices workspace. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase Order](actions/get-purchase-order.md) | read | Retrieves a purchase order from Zenvoices by purchase order number. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase orders from your Zenvoices workspace. |

### Tax Code

| Action | Operation | Description |
| --- | --- | --- |
| [List Tax Codes](actions/list-tax-codes.md) | read | Retrieves tax codes from your Zenvoices workspace. |

### Webhook Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Webhooks](actions/list-available-webhooks.md) | read | Retrieves available webhook event names from Zenvoices. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Subscriptions](actions/list-webhook-subscriptions.md) | read | Retrieves webhook subscriptions from your Zenvoices workspace. |

