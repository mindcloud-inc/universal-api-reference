# <img src="https://images.mindcloud.co/apps/icons/in-flow-inventory_1774547377487.png" alt="inFlow Inventory logo" width="28" height="28"> inFlow Inventory: Universal API

Inventory and order management for products, customers, vendors, purchasing, and stock movement in inFlow Inventory.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/inFlowInventory/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.inflowinventory.com
- **Vendor API docs:** https://cloudapi.inflowinventory.com/docs/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves an existing customer from inFlow Inventory. |
| [Insert or Update Customer](actions/insert-or-update-customer.md) | update | Inserts or updates a customer in inFlow Inventory. |
| [List Customers](actions/list-customers.md) | read | Retrieves customer records from inFlow Inventory. |

### Inventories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Inventory Summary](actions/get-product-inventory-summary.md) | read | Retrieves a product inventory summary from inFlow Inventory. |
| [List Multiple Product Inventory Summaries](actions/list-multiple-product-inventory-summaries.md) | read | Retrieves multiple product inventory summaries from inFlow Inventory. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location](actions/get-location.md) | read | Retrieves an existing location from inFlow Inventory. |
| [List Locations](actions/list-locations.md) | read | Retrieves location records from inFlow Inventory. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves an existing product from inFlow Inventory. |
| [Insert or Update Product](actions/insert-or-update-product.md) | update | Inserts or updates a product in inFlow Inventory. |
| [List Products](actions/list-products.md) | read | Retrieves product records from inFlow Inventory. |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase Order](actions/get-purchase-order.md) | read | Retrieves an existing purchase order from inFlow Inventory. |
| [Insert or Update Purchase Order](actions/insert-or-update-purchase-order.md) | update | Inserts or updates a purchase order in inFlow Inventory. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase orders from inFlow Inventory. |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sales Order](actions/get-sales-order.md) | read | Retrieves an existing sales order from inFlow Inventory. |
| [Insert or Update Sales Order](actions/insert-or-update-sales-order.md) | update | Inserts or updates a sales order in inFlow Inventory. |
| [List Sales Orders](actions/list-sales-orders.md) | read | Retrieves sales orders from inFlow Inventory. |

### Stock Movements

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stock Adjustment](actions/get-stock-adjustment.md) | read | Retrieves an existing stock adjustment from inFlow Inventory. |
| [Get Stock Transfer](actions/get-stock-transfer.md) | read | Retrieves an existing stock transfer from inFlow Inventory. |
| [Insert or Update Stock Transfer](actions/insert-or-update-stock-transfer.md) | update | Inserts or updates a stock transfer in inFlow Inventory. |
| [List Stock Adjustments](actions/list-stock-adjustments.md) | read | Retrieves stock adjustments from inFlow Inventory. |
| [List Stock Transfers](actions/list-stock-transfers.md) | read | Retrieves stock transfers from inFlow Inventory. |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vendor](actions/get-vendor.md) | read | Retrieves an existing vendor from inFlow Inventory. |
| [Insert or Update Vendor](actions/insert-or-update-vendor.md) | update | Inserts or updates a vendor in inFlow Inventory. |
| [List Vendors](actions/list-vendors.md) | read | Retrieves vendor records from inFlow Inventory. |

