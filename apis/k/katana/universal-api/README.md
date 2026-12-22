# <img src="https://images.mindcloud.co/apps/icons/katana_1773932294576.png" alt="Katana logo" width="28" height="28"> Katana: Universal API

Katana is a cloud manufacturing and inventory management platform for products, variants, materials, inventory, purchasing, sales, and production operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/katana/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://katanamrp.com/
- **Vendor API docs:** https://developer.katanamrp.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Current Factory](actions/retrieve-current-factory.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/katana/actions/retrieve-current-factory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Katana. |
| [List Customers](actions/list-customers.md) | read | Lists customers in your Katana account. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Katana. |

### Factory

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Current Factory](actions/retrieve-current-factory.md) | read | Retrieves the current factory from Katana. |

### Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [List Current Inventory](actions/list-current-inventory.md) | read | Lists current inventory records in Katana. |
| [List Variants with Negative Stock](actions/list-variants-with-negative-stock.md) | read | Lists variants with negative stock in Katana. |

### Inventory Movement

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Movements](actions/list-inventory-movements.md) | read | Lists inventory movements in your Katana account. |

### Inventory Reorder Point

| Action | Operation | Description |
| --- | --- | --- |
| [Update Reorder Point](actions/update-reorder-point.md) | update | Updates an inventory reorder point in Katana. |

### Inventory Safety Stock Level

| Action | Operation | Description |
| --- | --- | --- |
| [Update Safety Stock Level](actions/update-safety-stock-level.md) | update | Updates an inventory safety stock level in Katana. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read | Lists locations in your Katana account. |

### Manufacturing Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Manufacturing Order](actions/create-manufacturing-order.md) | create | Creates a new manufacturing order in Katana. |
| [List Manufacturing Orders](actions/list-manufacturing-orders.md) | read | Lists manufacturing orders in your Katana account. |
| [Retrieve Manufacturing Order](actions/retrieve-manufacturing-order.md) | read | Retrieves a manufacturing order by ID from Katana. |
| [Update Manufacturing Order](actions/update-manufacturing-order.md) | update | Updates an existing manufacturing order in Katana. |

### Material

| Action | Operation | Description |
| --- | --- | --- |
| [Create Material](actions/create-material.md) | create | Creates a new material in Katana. |
| [List Materials](actions/list-materials.md) | read | Lists materials in your Katana account. |
| [Retrieve Material](actions/retrieve-material.md) | read | Retrieves a material by ID from Katana. |
| [Update Material](actions/update-material.md) | update | Updates an existing material in Katana. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Katana. |
| [List Products](actions/list-products.md) | read | Lists products in your Katana account. |
| [Retrieve Product](actions/retrieve-product.md) | read | Retrieves a product by ID from Katana. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Katana. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Order](actions/create-purchase-order.md) | create | Creates a new purchase order in Katana. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Lists purchase orders in your Katana account. |
| [Receive Purchase Order](actions/receive-purchase-order.md) | update | Marks a purchase order as received in Katana. |
| [Retrieve Purchase Order](actions/retrieve-purchase-order.md) | read | Retrieves a purchase order by ID from Katana. |
| [Update Purchase Order](actions/update-purchase-order.md) | update | Updates an existing purchase order in Katana. |

### Sales Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Order](actions/create-sales-order.md) | create | Creates a new sales order in Katana. |
| [List Sales Orders](actions/list-sales-orders.md) | read | Lists sales orders in your Katana account. |
| [Retrieve Sales Order](actions/retrieve-sales-order.md) | read | Retrieves a sales order by ID from Katana. |
| [Update Sales Order](actions/update-sales-order.md) | update | Updates an existing sales order in Katana. |

### Sales Order Fulfillment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Order Fulfillment](actions/create-sales-order-fulfillment.md) | create | Creates a sales order fulfillment in Katana. |
| [List Sales Order Fulfillments](actions/list-sales-order-fulfillments.md) | read | Lists sales order fulfillments in Katana. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Create Supplier](actions/create-supplier.md) | create | Creates a new supplier in Katana. |
| [List Suppliers](actions/list-suppliers.md) | read | Lists suppliers in your Katana account. |
| [Update Supplier](actions/update-supplier.md) | update | Updates an existing supplier in Katana. |

### Variant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Variant](actions/create-variant.md) | create | Creates a new variant in Katana. |
| [List Variants](actions/list-variants.md) | read | Lists variants in your Katana account. |
| [Retrieve Variant](actions/retrieve-variant.md) | read | Retrieves a variant by ID from Katana. |
| [Update Variant](actions/update-variant.md) | update | Updates an existing variant in Katana. |

