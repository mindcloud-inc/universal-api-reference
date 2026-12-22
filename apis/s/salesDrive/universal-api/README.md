# <img src="https://images.mindcloud.co/apps/icons/sales-drive_1776454392944.png" alt="SalesDrive logo" width="28" height="28"> SalesDrive: Universal API

SalesDrive is a Ukrainian CRM for online stores and sales teams, with API coverage for orders, products, payments, documents, calls, delivery/payment metadata, and currency rates.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/salesDrive/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://salesdrive.com.ua/
- **Vendor API docs:** https://salesdrive.com.ua/knowledge/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Order Statuses](actions/list-order-statuses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesDrive/actions/list-order-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Act

| Action | Operation | Description |
| --- | --- | --- |
| [List Acts](actions/list-acts.md) | read | Retrieves a list of act documents from SalesDrive. |

### Cash Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Cash Orders](actions/list-cash-orders.md) | read | Retrieves a list of cash orders from SalesDrive. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Upsert Categories](actions/upsert-categories.md) | update | Creates or updates categories in SalesDrive. |

### Check

| Action | Operation | Description |
| --- | --- | --- |
| [List Checks](actions/list-checks.md) | read | Retrieves a list of checks from SalesDrive. |

### Contract

| Action | Operation | Description |
| --- | --- | --- |
| [List Contracts](actions/list-contracts.md) | read | Retrieves a list of contracts from SalesDrive. |

### Currency Rate

| Action | Operation | Description |
| --- | --- | --- |
| [List Currency Rates](actions/list-currency-rates.md) | read | Retrieves current currency rates from SalesDrive. |
| [Update Currency Rates](actions/update-currency-rates.md) | update | Updates current currency rates in SalesDrive. |

### Delivery Method

| Action | Operation | Description |
| --- | --- | --- |
| [List Delivery Methods](actions/list-delivery-methods.md) | read | Retrieves available delivery methods from SalesDrive. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves a list of invoices from SalesDrive. |

### Manager

| Action | Operation | Description |
| --- | --- | --- |
| [Get Manager By Phone Number](actions/get-manager-by-phone-number.md) | read | Retrieves manager and contact details by phone number in SalesDrive. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in SalesDrive. |
| [List Orders](actions/list-orders.md) | read | Retrieves a list of orders from SalesDrive. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in SalesDrive. |

### Order Note

| Action | Operation | Description |
| --- | --- | --- |
| [Add Order Note](actions/add-order-note.md) | create | Adds a note to an order in SalesDrive. |

### Order Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Statuses](actions/list-order-statuses.md) | read | Retrieves available order statuses from SalesDrive. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/list-payments.md) | read | Retrieves a list of payments from SalesDrive. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Methods](actions/list-payment-methods.md) | read | Retrieves available payment methods from SalesDrive. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Upsert Products](actions/upsert-products.md) | update | Creates or updates products in SalesDrive. |

### Product Arrival

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Arrivals](actions/list-product-arrivals.md) | read | Retrieves product arrival records from SalesDrive. |

### Sales Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Invoices](actions/list-sales-invoices.md) | read | Retrieves a list of sales invoices from SalesDrive. |

