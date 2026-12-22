# <img src="https://images.mindcloud.co/apps/icons/ido-af-snu-en-logos_1775077249213.jpeg" alt="Stockpilot logo" width="28" height="28"> Stockpilot: Universal API

Manage inventory, products, orders, and sales channels

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stockpilot/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://stockpilot.com
- **Vendor API docs:** https://api.stockpilot.dev/redoc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify API Credentials](actions/verify-api-credentials.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/verify-api-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [Create Brand](actions/create-brand.md) | create | Creates a new brand in Stockpilot. |
| [List Brands](actions/list-brands.md) | read | Retrieves brands from Stockpilot. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in Stockpilot. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Stockpilot. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Stockpilot. |

### Inventory Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inventory Item](actions/create-inventory-item.md) | create | Creates a new inventory item in Stockpilot. |
| [Get Inventory Item](actions/get-inventory-item.md) | read | Retrieves an inventory item from Stockpilot. |
| [List Inventory Items](actions/list-inventory-items.md) | read | Retrieves inventory items from Stockpilot. |
| [Update Inventory Item](actions/update-inventory-item.md) | update | Updates an existing inventory item in Stockpilot. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Send Invoice](actions/send-invoice.md) | create | Sends an invoice for an order in Stockpilot. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice for Order](actions/get-invoice-for-order.md) | read | Retrieves an invoice for an order in Stockpilot. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Update Ordered Item Details](actions/update-ordered-item-details.md) | update | Updates an ordered item in Stockpilot. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Sales Analytics](actions/get-item-sales-analytics.md) | read | Retrieves item sales analytics from Stockpilot. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in Stockpilot. |
| [Fulfil Order](actions/fulfil-order.md) | update | Updates an order as fulfilled in Stockpilot. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Order](actions/cancel-order.md) | update | Updates an order as canceled in Stockpilot. |
| [Delete Entire Order](actions/delete-entire-order.md) | delete | Deletes an order from Stockpilot. |
| [Get Single Order](actions/get-single-order.md) | read | Retrieves an order from Stockpilot. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Stockpilot. |
| [List Orders with Cancellation Requests](actions/list-orders-with-cancellation-requests.md) | read | Retrieves orders with cancellation requests from Stockpilot. |
| [Update Order Status](actions/update-order-status.md) | update | Updates an order status in Stockpilot. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Verify API Credentials](actions/verify-api-credentials.md) | read | Retrieves organization details for the current Stockpilot credentials. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Stockpilot. |
| [Get Product by ID](actions/get-product-by-id.md) | read | Retrieves a product from Stockpilot. |
| [List Products](actions/list-products.md) | read | Retrieves products from Stockpilot. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sales Summary](actions/get-sales-summary.md) | read | Retrieves sales summary analytics from Stockpilot. |

### Sales Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Channels](actions/list-sales-channels.md) | read | Retrieves sales channels from Stockpilot. |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fulfillment Details](actions/get-fulfillment-details.md) | read | Retrieves fulfillment details for an order in Stockpilot. |
| [Get Label Suggestion](actions/get-label-suggestion.md) | read | Retrieves shipping label suggestions from Stockpilot. |
| [List Shipping Integrations](actions/list-shipping-integrations.md) | read | Retrieves shipping integrations from Stockpilot. |
| [Request Shipping Label](actions/request-shipping-label.md) | create | Requests a shipping label in Stockpilot. |
| [Retrieve Shipping Label](actions/retrieve-shipping-label.md) | read | Retrieves a shipping label from Stockpilot. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves suppliers from Stockpilot. |

### Warehouse

| Action | Operation | Description |
| --- | --- | --- |
| [List Warehouses](actions/list-warehouses.md) | read | Retrieves warehouses from Stockpilot. |

### Warehouse Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Warehouse Items](actions/list-warehouse-items.md) | read | Retrieves inventory items from a Stockpilot warehouse. |

