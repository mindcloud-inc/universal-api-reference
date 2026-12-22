# <img src="https://images.mindcloud.co/apps/icons/eenvoudig-factureren_1776086488331.png" alt="EenvoudigFactureren logo" width="28" height="28"> EenvoudigFactureren: Universal API

EenvoudigFactureren provides invoicing, quotes, orders, customer, supplier, project, payment, and accounting document operations for Belgian billing workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eenvoudigFactureren/latest
- **Category:** Commerce / Accounting
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://eenvoudigfactureren.be
- **Vendor API docs:** https://help.eenvoudigfactureren.be/support/solutions/101000176283

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Account](actions/get-current-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eenvoudigFactureren/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Account](actions/get-current-account.md) | read | Retrieves the current account from EenvoudigFactureren. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from EenvoudigFactureren. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in EenvoudigFactureren. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from EenvoudigFactureren. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from EenvoudigFactureren. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in EenvoudigFactureren. |

### Client Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Client Contacts](actions/list-client-contacts.md) | read | Retrieves client contacts from EenvoudigFactureren. |

### Custom Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Document](actions/get-custom-document.md) | read | Retrieves a custom document from EenvoudigFactureren. |
| [List Custom Documents](actions/list-custom-documents.md) | read | Retrieves custom documents from EenvoudigFactureren. |

### Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [Get Delivery](actions/get-delivery.md) | read | Retrieves a delivery from EenvoudigFactureren. |
| [List Deliveries](actions/list-deliveries.md) | read | Retrieves deliveries from EenvoudigFactureren. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in EenvoudigFactureren. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from EenvoudigFactureren. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from EenvoudigFactureren. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in EenvoudigFactureren. |

### Invoice Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoice Items](actions/list-invoice-items.md) | read | Retrieves invoice items from EenvoudigFactureren. |

### Invoice Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoice Payments](actions/list-invoice-payments.md) | read | Retrieves invoice payments from EenvoudigFactureren. |

### Invoice Remark

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoice Remarks](actions/list-invoice-remarks.md) | read | Retrieves invoice remarks from EenvoudigFactureren. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in EenvoudigFactureren. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from EenvoudigFactureren. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from EenvoudigFactureren. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in EenvoudigFactureren. |

### Order Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Items](actions/list-order-items.md) | read | Retrieves order items from EenvoudigFactureren. |

### Payment Request

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment Request](actions/get-payment-request.md) | read | Retrieves a payment request from EenvoudigFactureren. |
| [List Payment Requests](actions/list-payment-requests.md) | read | Retrieves payment requests from EenvoudigFactureren. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from EenvoudigFactureren. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from EenvoudigFactureren. |

### Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [List Purchases](actions/list-purchases.md) | read | Retrieves purchases from EenvoudigFactureren. |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quote](actions/create-quote.md) | create | Creates a new quote in EenvoudigFactureren. |
| [Get Quote](actions/get-quote.md) | read | Retrieves a quote from EenvoudigFactureren. |
| [List Quotes](actions/list-quotes.md) | read | Retrieves quotes from EenvoudigFactureren. |
| [Update Quote](actions/update-quote.md) | update | Updates an existing quote in EenvoudigFactureren. |

### Quote Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Quote Items](actions/list-quote-items.md) | read | Retrieves quote items from EenvoudigFactureren. |

### Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Get Receipt](actions/get-receipt.md) | read | Retrieves a receipt from EenvoudigFactureren. |
| [List Receipts](actions/list-receipts.md) | read | Retrieves receipts from EenvoudigFactureren. |

### Stock Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stock Item](actions/get-stock-item.md) | read | Retrieves a stock item from EenvoudigFactureren. |
| [List Stock Items](actions/list-stock-items.md) | read | Retrieves stock items from EenvoudigFactureren. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from EenvoudigFactureren. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from EenvoudigFactureren. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves suppliers from EenvoudigFactureren. |

