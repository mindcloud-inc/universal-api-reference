# <img src="https://images.mindcloud.co/apps/icons/visma-eaccounting_1774297176089.png" alt="Visma eAccounting logo" width="28" height="28"> Visma eAccounting: Universal API

Manage customers, quotes, orders, and invoices in Visma eAccounting

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vismaEAccounting/latest
- **Category:** Commerce / Accounting
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://eaccounting.vismaonline.com/
- **Vendor API docs:** https://eaccountingapi.vismaonline.com/scalar/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vismaEAccounting/actions/list-customers/run" \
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

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Create Article](actions/create-article.md) | create | Creates a new article in Visma eAccounting. |
| [Get Article](actions/get-article.md) | read | Retrieves an article from Visma eAccounting. |
| [List Articles](actions/list-articles.md) | read | Retrieves all articles from Visma eAccounting. |
| [Replace Article](actions/replace-article.md) | update | Updates an existing article in Visma eAccounting. |

### Backorder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order Backorder](actions/create-order-backorder.md) | create | Creates a backorder from an order in Visma eAccounting. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Visma eAccounting. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from Visma eAccounting. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Visma eAccounting. |
| [List Customers](actions/list-customers.md) | read | Retrieves all customers from Visma eAccounting. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Visma eAccounting. |

### Customer Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Invoice](actions/create-customer-invoice.md) | create | Creates a new customer invoice in Visma eAccounting. |
| [Get Customer Invoice](actions/get-customer-invoice.md) | read | Retrieves a customer invoice from Visma eAccounting. |
| [List Customer Invoices](actions/list-customer-invoices.md) | read | Retrieves all customer invoices from Visma eAccounting. |
| [Send Customer Invoice Email](actions/send-customer-invoice-email.md) | create | Sends a customer invoice email from Visma eAccounting. |
| [Void Customer Invoice](actions/void-customer-invoice.md) | update | Voids an existing customer invoice in Visma eAccounting. |

### Customer Invoice Draft

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Customer Invoice Draft To Customer Invoice](actions/convert-customer-invoice-draft-to-customer-invoice.md) | create | Creates a customer invoice from a draft in Visma eAccounting. |
| [Create Customer Invoice Draft](actions/create-customer-invoice-draft.md) | create | Creates a new customer invoice draft in Visma eAccounting. |
| [Delete Customer Invoice Draft](actions/delete-customer-invoice-draft.md) | delete | Deletes an existing customer invoice draft from Visma eAccounting. |
| [Get Customer Invoice Draft](actions/get-customer-invoice-draft.md) | read | Retrieves a customer invoice draft from Visma eAccounting. |
| [List Customer Invoice Drafts](actions/list-customer-invoice-drafts.md) | read | Retrieves all customer invoice drafts from Visma eAccounting. |
| [Replace Customer Invoice Draft](actions/replace-customer-invoice-draft.md) | update | Updates an existing customer invoice draft in Visma eAccounting. |

### Customer Invoice Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Invoice Payment](actions/create-customer-invoice-payment.md) | create | Creates a customer invoice payment in Visma eAccounting. |

### Customer Invoice Payment Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [Send Customer Invoice Payment Reminder](actions/send-customer-invoice-payment-reminder.md) | create | Creates a payment reminder for a customer invoice in Visma eAccounting. |

### Customer Invoice Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Invoice PDF](actions/get-customer-invoice-pdf.md) | read | Retrieves a customer invoice PDF from Visma eAccounting. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Order](actions/complete-order.md) | update | Completes an existing order in Visma eAccounting. |
| [Convert Order To Customer Invoice](actions/convert-order-to-customer-invoice.md) | create | Creates a customer invoice from an order in Visma eAccounting. |
| [Create Order](actions/create-order.md) | create | Creates a new order in Visma eAccounting. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Visma eAccounting. |
| [List Orders](actions/list-orders.md) | read | Retrieves all orders from Visma eAccounting. |
| [Send Order Email](actions/send-order-email.md) | create | Sends an order email from Visma eAccounting. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in Visma eAccounting. |

### Order Print

| Action | Operation | Description |
| --- | --- | --- |
| [Print Order As PDF](actions/print-order-as-pdf.md) | read | Retrieves an order PDF from Visma eAccounting. |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Quote](actions/accept-quote.md) | update | Accepts an existing quote in Visma eAccounting. |
| [Convert Quote To Customer Invoice](actions/convert-quote-to-customer-invoice.md) | create | Creates a customer invoice from a quote in Visma eAccounting. |
| [Convert Quote To Order](actions/convert-quote-to-order.md) | create | Creates an order from a quote in Visma eAccounting. |
| [Create Quote](actions/create-quote.md) | create | Creates a new quote in Visma eAccounting. |
| [Get Quote](actions/get-quote.md) | read | Retrieves a quote from Visma eAccounting. |
| [List Quotes](actions/list-quotes.md) | read | Retrieves all quotes from Visma eAccounting. |
| [Send Quote Email](actions/send-quote-email.md) | create | Sends a quote email from Visma eAccounting. |
| [Update Quote](actions/update-quote.md) | update | Updates an existing quote in Visma eAccounting. |

