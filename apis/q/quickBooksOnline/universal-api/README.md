# <img src="https://images.mindcloud.co/apps/icons/quick-books-online_1776804726327.png" alt="QuickBooks Online logo" width="28" height="28"> QuickBooks Online: Universal API

Manage invoices, customers, vendors, bills, reports, and accounting data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/quickBooksOnline/latest
- **Category:** Commerce / Accounting
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://quickbooks.intuit.com/online
- **Vendor API docs:** https://developer.intuit.com/app/developer/qbo/docs/api/accounting/all-entities

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (37)

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create |  |
| [Get Account](actions/get-account.md) | read |  |
| [List Accounts](actions/list-accounts.md) | read |  |

### Bills

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bill](actions/create-bill.md) | create |  |
| [Create Bill (Expense Lines)](actions/create-bill-expense-lines.md) | create |  |
| [Get Bill](actions/get-bill.md) | read |  |
| [List Bills](actions/list-bills.md) | read |  |
| [Update Bill](actions/update-bill.md) | update |  |

### Budget

| Action | Operation | Description |
| --- | --- | --- |
| [Create Budget](actions/create-budget.md) | create |  |
| [Get Budget](actions/get-budget.md) | read |  |
| [List Budgets](actions/list-budgets.md) | read |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [Get Customer](actions/get-customer.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |

### Income Statements

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profit and Loss](actions/get-profit-and-loss.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create |  |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |
| [Send Invoice](actions/send-invoice.md) | update |  |
| [Update Invoice](actions/update-invoice.md) | update |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create |  |
| [Get Item](actions/get-item.md) | read |  |
| [List Items](actions/list-items.md) | read |  |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Order](actions/create-purchase-order.md) | create |  |
| [Get Purchase Order](actions/get-purchase-order.md) | read |  |
| [List Purchase Orders](actions/list-purchase-orders.md) | read |  |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Query](actions/query.md) | read |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Update Sales Receipt](actions/update-sales-receipt.md) | update |  |

### Sales Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Receipts](actions/list-sales-receipts.md) | read |  |

### Transaction Detail By Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction Detail by Account](actions/get-transaction-detail-by-account.md) | read |  |

### Transaction List

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction List](actions/get-transaction-list.md) | read |  |

### Transaction List By Vendor

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction List by Vendor](actions/get-transaction-list-by-vendor.md) | read |  |

### Transaction List With Splits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction List with Splits](actions/get-transaction-list-with-splits.md) | read |  |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vendor](actions/create-vendor.md) | create |  |
| [Get Vendor](actions/get-vendor.md) | read |  |
| [List Vendors](actions/list-vendors.md) | read |  |

