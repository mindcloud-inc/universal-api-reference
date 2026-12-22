# <img src="https://images.mindcloud.co/apps/icons/invoice-berry_1774303470382.png" alt="InvoiceBerry logo" width="28" height="28"> InvoiceBerry: Universal API

Create invoices and quotes, track expenses, and manage clients

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/invoiceBerry/latest
- **Category:** Commerce / Accounting
- **Actions:** 45
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.invoiceberry.com
- **Vendor API docs:** https://www.invoiceberry.com/api-documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Currencies](actions/list-currencies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invoiceBerry/actions/list-currencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (45)

### Credit Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Note](actions/get-credit-note.md) | read |  |
| [Get Total Credit Notes](actions/get-total-credit-notes.md) | read |  |
| [List Credit Notes](actions/list-credit-notes.md) | read |  |
| [Update Credit Note](actions/update-credit-note.md) | update |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client](actions/get-client.md) | read |  |
| [Get Total Clients](actions/get-total-clients.md) | read |  |
| [List Client Reports](actions/list-client-reports.md) | read |  |
| [List Clients](actions/list-clients.md) | read |  |
| [List Credit Note Client Contacts](actions/list-credit-note-client-contacts.md) | read |  |
| [List Invoice Client Contacts](actions/list-invoice-client-contacts.md) | read |  |
| [List Quote Client Contacts](actions/list-quote-client-contacts.md) | read |  |
| [Update Client](actions/update-client.md) | update |  |

### Expenses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense](actions/create-expense.md) | create |  |
| [Get Expense](actions/get-expense.md) | read |  |
| [Get Total Expenses](actions/get-total-expenses.md) | read |  |
| [Update Expense](actions/update-expense.md) | update |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [Get Recurring Invoice](actions/get-recurring-invoice.md) | read |  |
| [Get Total Invoices](actions/get-total-invoices.md) | read |  |
| [Get Total Recurring Invoices](actions/get-total-recurring-invoices.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |
| [List Recurring Invoices](actions/list-recurring-invoices.md) | read |  |
| [Update Invoice](actions/update-invoice.md) | update |  |
| [Update Recurring Invoice](actions/update-recurring-invoice.md) | update |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create |  |
| [Get Item](actions/get-item.md) | read |  |
| [Get Total Items](actions/get-total-items.md) | read |  |
| [List Items](actions/list-items.md) | read |  |
| [Update Item](actions/update-item.md) | update |  |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Methods](actions/list-payment-methods.md) | read |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client Credit History](actions/get-client-credit-history.md) | read |  |

### Tax Rates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tax](actions/create-tax.md) | create |  |
| [List Taxes](actions/list-taxes.md) | read |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense Category](actions/create-expense-category.md) | create |  |
| [Get Quote](actions/get-quote.md) | read |  |
| [Get Total Quotes](actions/get-total-quotes.md) | read |  |
| [List Countries](actions/list-countries.md) | read |  |
| [List Currencies](actions/list-currencies.md) | read |  |
| [List Expense Categories](actions/list-expense-categories.md) | read |  |
| [List Languages](actions/list-languages.md) | read |  |
| [List Quotes](actions/list-quotes.md) | read |  |
| [List Recurring Frequencies](actions/list-recurring-frequencies.md) | read |  |
| [Update Quote](actions/update-quote.md) | update |  |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense Vendor](actions/create-expense-vendor.md) | create |  |
| [List Expense Vendors](actions/list-expense-vendors.md) | read |  |

