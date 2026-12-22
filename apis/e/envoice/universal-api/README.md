# <img src="https://images.mindcloud.co/apps/icons/envoice-icon_1776695816086.png" alt="Envoice logo" width="28" height="28"> Envoice: Universal API

Envoice helps businesses manage clients, invoices, work types, taxes, payment providers, and supporting reference data through its REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/envoice/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 61
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.envoice.in
- **Vendor API docs:** https://www.envoice.in/reference/api/docs/v1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Countries](actions/list-countries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/envoice/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (61)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice Category](actions/create-invoice-category.md) | create | Creates a new invoice category in Envoice. |
| [Delete Invoice Category](actions/delete-invoice-category.md) | delete | Deletes an existing invoice category from Envoice. |
| [List Invoice Categories](actions/list-invoice-categories.md) | read | Retrieves invoice categories from Envoice. |
| [Update Invoice Category](actions/update-invoice-category.md) | update | Updates an existing invoice category in Envoice. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Can Delete Client](actions/can-delete-client.md) | read | Checks whether a client can be deleted in Envoice. |
| [Create Client](actions/create-client.md) | create | Creates a new client in Envoice. |
| [Delete Client](actions/delete-client.md) | delete | Deletes an existing client from Envoice. |
| [Get Client Details](actions/get-client-details.md) | read | Retrieves client details from Envoice. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Envoice. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Envoice. |

### Estimates

| Action | Operation | Description |
| --- | --- | --- |
| [Change Estimation Status](actions/change-estimation-status.md) | update | Updates an estimation status in Envoice. |
| [Create Estimation](actions/create-estimation.md) | create | Creates a new estimation in Envoice. |
| [Delete Estimation](actions/delete-estimation.md) | delete | Deletes an existing estimation from Envoice. |
| [Get Estimation Details](actions/get-estimation-details.md) | read | Retrieves estimation details from Envoice. |
| [Get Estimation Share URI](actions/get-estimation-share-uri.md) | read | Retrieves a shared estimation URL from Envoice. |
| [Get Estimation Status](actions/get-estimation-status.md) | read | Retrieves an estimation status from Envoice. |
| [List Estimations](actions/list-estimations.md) | read | Retrieves estimations from Envoice. |
| [Send Estimation to Client](actions/send-estimation-to-client.md) | update | Sends an estimation to a client in Envoice. |
| [Update Estimation](actions/update-estimation.md) | update | Updates an existing estimation in Envoice. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Change Invoice Status](actions/change-invoice-status.md) | update | Updates an invoice status in Envoice. |
| [Convert Estimation to Invoice](actions/convert-estimation-to-invoice.md) | create | Converts an estimation to an invoice in Envoice. |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Envoice. |
| [Delete Invoice](actions/delete-invoice.md) | delete | Deletes an existing invoice from Envoice. |
| [Get Invoice Details](actions/get-invoice-details.md) | read | Retrieves invoice details from Envoice. |
| [Get Invoice PDF Link](actions/get-invoice-pdf-link.md) | read | Retrieves an invoice PDF URL from Envoice. |
| [Get Invoice Share URI](actions/get-invoice-share-uri.md) | read | Retrieves a shared invoice URL from Envoice. |
| [Get Invoice Status](actions/get-invoice-status.md) | read | Retrieves an invoice status from Envoice. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Envoice. |
| [Send Invoice to Accountant](actions/send-invoice-to-accountant.md) | update | Sends an invoice to an accountant in Envoice. |
| [Send Invoice to Client](actions/send-invoice-to-client.md) | update | Sends an invoice to a client in Envoice. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in Envoice. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Change Order Shipping Details](actions/change-order-shipping-details.md) | update | Updates order shipping details in Envoice. |
| [Change Order Status](actions/change-order-status.md) | update | Updates an order status in Envoice. |
| [Create Order](actions/create-order.md) | create | Creates a new order in Envoice. |
| [Delete Order](actions/delete-order.md) | delete | Deletes an existing order from Envoice. |
| [Get Order Details](actions/get-order-details.md) | read | Retrieves order details from Envoice. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Envoice. |

### Payment Intents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Link](actions/create-payment-link.md) | create | Creates a new payment link in Envoice. |
| [Delete Payment Link](actions/delete-payment-link.md) | delete | Deletes an existing payment link from Envoice. |
| [Get Payment Link URI](actions/get-payment-link-uri.md) | read | Retrieves a payment link URL from Envoice. |
| [List Payment Links](actions/list-payment-links.md) | read | Retrieves payment links from Envoice. |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Payment Providers](actions/list-supported-payment-providers.md) | read | Retrieves supported payment providers from Envoice. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Envoice. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from Envoice. |
| [Get Product Details](actions/get-product-details.md) | read | Retrieves product details from Envoice. |
| [List Products](actions/list-products.md) | read | Retrieves products from Envoice. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Envoice. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Create Work Type](actions/create-work-type.md) | create | Creates a new work type in Envoice. |
| [Delete Work Type](actions/delete-work-type.md) | delete | Deletes an existing work type from Envoice. |
| [Get Work Type Details](actions/get-work-type-details.md) | read | Retrieves work type details from Envoice. |
| [List Work Types](actions/list-work-types.md) | read | Retrieves work types from Envoice. |
| [Search Work Types](actions/search-work-types.md) | read | Finds work types in Envoice by query. |
| [Update Work Type](actions/update-work-type.md) | update | Updates an existing work type in Envoice. |

### Tax Rates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tax Rate](actions/create-tax-rate.md) | create | Creates a new tax rate in Envoice. |
| [Delete Tax Rate](actions/delete-tax-rate.md) | delete | Deletes an existing tax rate from Envoice. |
| [List Tax Rates](actions/list-tax-rates.md) | read | Retrieves tax rates from Envoice. |
| [Update Tax Rate](actions/update-tax-rate.md) | update | Updates an existing tax rate in Envoice. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves supported countries from Envoice. |
| [List Currencies](actions/list-currencies.md) | read | Retrieves supported currencies from Envoice. |
| [List Date Formats](actions/list-date-formats.md) | read | Retrieves supported date formats from Envoice. |
| [List UI Languages](actions/list-ui-languages.md) | read | Retrieves supported UI languages from Envoice. |

