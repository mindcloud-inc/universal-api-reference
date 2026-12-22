# <img src="https://images.mindcloud.co/apps/icons/s-telorder_1776111394909.png" alt="STEL Order logo" width="28" height="28"> STEL Order: Universal API

STEL Order connector

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sTELOrder/latest
- **Category:** Commerce / ERP
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.stelorder.com/en/
- **Vendor API docs:** https://help.stelorder.com/hc/es/articles/7099722989213-API

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Clients](actions/list-clients.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-clients/run" \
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

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [List Addresses](actions/list-addresses.md) | read | Retrieves a list of addresses from STEL Order. |

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [List Item Images](actions/list-item-images.md) | read | Retrieves a list of item images from STEL Order. |

### Bank Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Bank Accounts](actions/list-bank-accounts.md) | read | Retrieves a list of bank accounts from STEL Order. |

### Calendars

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendars](actions/list-calendars.md) | read | Retrieves a list of calendars from STEL Order. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Categories](actions/list-account-categories.md) | read | Retrieves a list of account categories from STEL Order. |
| [List Event Types](actions/list-event-types.md) | read | Retrieves a list of event types from STEL Order. |
| [List Expense Categories](actions/list-expense-categories.md) | read | Retrieves a list of expense categories from STEL Order. |
| [List Product Categories](actions/list-product-categories.md) | read | Retrieves a list of product categories from STEL Order. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from STEL Order. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [List Clients](actions/list-clients.md) | read | Retrieves a list of clients from STEL Order. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves a list of events from STEL Order. |

### Expenses

| Action | Operation | Description |
| --- | --- | --- |
| [List Expenses](actions/list-expenses.md) | read | Retrieves a list of expenses from STEL Order. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Ordinary Invoices](actions/list-ordinary-invoices.md) | read | Retrieves a list of ordinary invoices from STEL Order. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [List Potential Clients](actions/list-potential-clients.md) | read | Retrieves a list of potential clients from STEL Order. |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Options](actions/list-payment-options.md) | read | Retrieves a list of payment options from STEL Order. |

### Payment Terms

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Terms](actions/list-payment-terms.md) | read | Retrieves a list of payment terms from STEL Order. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [List Ordinary Invoice Receipts](actions/list-ordinary-invoice-receipts.md) | read | Retrieves a list of ordinary invoice receipts from STEL Order. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [List Item Rates](actions/list-item-rates.md) | read | Retrieves a list of item rates from STEL Order. |

### Problems

| Action | Operation | Description |
| --- | --- | --- |
| [List Error Codes](actions/list-error-codes.md) | read | Retrieves a list of STEL Order API error codes. |

### Product Variants

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Components](actions/list-product-components.md) | read | Retrieves a list of product components from STEL Order. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves a list of products from STEL Order. |

### Refunds

| Action | Operation | Description |
| --- | --- | --- |
| [List Refund Invoice Receipts](actions/list-refund-invoice-receipts.md) | read | Retrieves a list of refund invoice receipts from STEL Order. |
| [List Refund Invoices](actions/list-refund-invoices.md) | read | Retrieves a list of refund invoices from STEL Order. |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Orders](actions/list-sales-orders.md) | read | Retrieves a list of sales orders from STEL Order. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [List Services](actions/list-services.md) | read | Retrieves a list of services from STEL Order. |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [List Delivery Options](actions/list-delivery-options.md) | read | Retrieves a list of delivery options from STEL Order. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Document States](actions/list-document-states.md) | read | Retrieves a list of document states from STEL Order. |
| [List Expense States](actions/list-expense-states.md) | read | Retrieves a list of expense states from STEL Order. |

### Warehouses

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Warehouses](actions/list-product-warehouses.md) | read | Retrieves a list of product warehouses from STEL Order. |

### Work Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Work Orders](actions/list-work-orders.md) | read | Retrieves a list of work orders from STEL Order. |

