# <img src="https://images.mindcloud.co/apps/icons/invoice-ninja_1774026955720.png" alt="Invoice Ninja logo" width="28" height="28"> Invoice Ninja: Universal API

Create invoices, manage clients, track expenses, and get paid

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/invoiceNinja/latest
- **Category:** Commerce / Accounting
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.invoiceninja.com
- **Vendor API docs:** https://api-docs.invoicing.co/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Payment Terms](actions/list-payment-terms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invoiceNinja/actions/list-payment-terms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Client Actions](actions/bulk-client-actions.md) | update |  |
| [Client Statement PDF](actions/client-statement-pdf.md) | read |  |
| [Create Client](actions/create-client.md) | create |  |
| [List Clients](actions/list-clients.md) | read |  |
| [Show Client](actions/show-client.md) | read |  |
| [Update Client](actions/update-client.md) | update |  |
| [Update Tax Data](actions/update-tax-data.md) | update |  |

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense](actions/create-expense.md) | create |  |
| [List Expenses](actions/list-expenses.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Invoice Actions](actions/bulk-invoice-actions.md) | update |  |
| [Create Invoice](actions/create-invoice.md) | create |  |
| [Custom Invoice Action](actions/custom-invoice-action.md) | update |  |
| [Download Invoice PDF](actions/download-invoice-pdf.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |
| [Show Invoice](actions/show-invoice.md) | read |  |
| [Update Invoice](actions/update-invoice.md) | update |  |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment](actions/create-payment.md) | create |  |
| [List Payments](actions/list-payments.md) | read |  |
| [Refund Payment](actions/refund-payment.md) | update |  |
| [Show Payment](actions/show-payment.md) | read |  |
| [Update Payment](actions/update-payment.md) | update |  |

### Payment Term

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Terms](actions/list-payment-terms.md) | read |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [List Products](actions/list-products.md) | read |  |
| [Show Product](actions/show-product.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Quote Actions](actions/bulk-quote-actions.md) | update |  |
| [Create Quote](actions/create-quote.md) | create |  |
| [Custom Quote Action](actions/custom-quote-action.md) | update |  |
| [Download Quote PDF](actions/download-quote-pdf.md) | read |  |
| [List Quotes](actions/list-quotes.md) | read |  |
| [Show Quote](actions/show-quote.md) | read |  |
| [Update Quote](actions/update-quote.md) | update |  |

### Recurring Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recurring Invoice](actions/create-recurring-invoice.md) | create |  |
| [List Recurring Invoices](actions/list-recurring-invoices.md) | read |  |
| [Show Recurring Invoice](actions/show-recurring-invoice.md) | read |  |
| [Update Recurring Invoice](actions/update-recurring-invoice.md) | update |  |

### Tax Rate

| Action | Operation | Description |
| --- | --- | --- |
| [List Tax Rates](actions/list-tax-rates.md) | read |  |

### Vendor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vendor](actions/create-vendor.md) | create |  |
| [List Vendors](actions/list-vendors.md) | read |  |

