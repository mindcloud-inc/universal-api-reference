# <img src="https://images.mindcloud.co/apps/icons/base-linker_1773750535732.png" alt="BaseLinker logo" width="28" height="28"> BaseLinker: Universal API

Manage orders, inventory, shipments, and ecommerce operations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/baseLinker/latest
- **Category:** Commerce
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://base.com/
- **Vendor API docs:** https://api.baselinker.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Order Sources](actions/get-order-sources.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/baseLinker/actions/get-order-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Inventories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventories](actions/get-inventories.md) | read | Retrieves inventories from BaseLinker. |

### Order Product

| Action | Operation | Description |
| --- | --- | --- |
| [Add Order Product](actions/add-order-product.md) | create | Adds a product to an order in BaseLinker. |
| [Delete Order Product](actions/delete-order-product.md) | delete | Deletes a product from an order in BaseLinker. |
| [Set Order Product Fields](actions/set-order-product-fields.md) | update | Updates order product fields in BaseLinker. |

### Order Source

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Sources](actions/get-order-sources.md) | read | Retrieves order sources from BaseLinker. |

### Order Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Statuses](actions/get-order-statuses.md) | read | Retrieves order statuses from BaseLinker. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Orders](actions/get-orders.md) | read | Retrieves orders from BaseLinker. |
| [Get Orders by Email](actions/get-orders-by-email.md) | read | Finds orders in BaseLinker by email address. |
| [Set Order Fields](actions/set-order-fields.md) | update | Updates order fields in BaseLinker. |
| [Set Order Status](actions/set-order-status.md) | update | Updates an order status in BaseLinker. |
| [Set Order Statuses](actions/set-order-statuses.md) | update | Updates multiple order statuses in BaseLinker. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Payments History](actions/get-order-payments-history.md) | read | Retrieves payment history for an order in BaseLinker. |
| [Set Order Payment](actions/set-order-payment.md) | update | Updates order payment details in BaseLinker. |

### Product Stock

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventory Products Stock](actions/get-inventory-products-stock.md) | read | Retrieves inventory product stock from BaseLinker. |
| [Update Inventory Products Stock](actions/update-inventory-products-stock.md) | update | Updates inventory product stock in BaseLinker. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventory Products Data](actions/get-inventory-products-data.md) | read | Retrieves inventory product details from BaseLinker. |
| [Get Inventory Products List](actions/get-inventory-products-list.md) | read | Retrieves basic inventory product data from BaseLinker. |
| [Get Inventory Products Prices](actions/get-inventory-products-prices.md) | read | Retrieves inventory product prices from BaseLinker. |
| [Update Inventory Products Prices](actions/update-inventory-products-prices.md) | update | Updates inventory product prices in BaseLinker. |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Package](actions/create-package.md) | create | Creates a shipping package in BaseLinker. |
| [Get Courier Accounts](actions/get-courier-accounts.md) | read | Retrieves courier accounts from BaseLinker. |
| [Get Couriers List](actions/get-couriers-list.md) | read | Retrieves couriers from BaseLinker. |
| [Get Order Packages](actions/get-order-packages.md) | read | Retrieves packages for an order from BaseLinker. |

### Warehouses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventory Warehouses](actions/get-inventory-warehouses.md) | read | Retrieves inventory warehouses from BaseLinker. |

