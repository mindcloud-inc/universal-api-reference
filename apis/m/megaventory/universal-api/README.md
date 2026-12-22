# <img src="https://images.mindcloud.co/apps/icons/megaventory_1774904992210.png" alt="Megaventory logo" width="28" height="28"> Megaventory: Universal API

Manage inventory, orders, products, suppliers, and manufacturing workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/megaventory/latest
- **Category:** Commerce / ERP
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://megaventory.com
- **Vendor API docs:** https://api.megaventory.com/v2017a/metadata

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/megaventory/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Contact Person

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Persons](actions/list-contact-persons.md) | read | Retrieves contact person records from Megaventory. |
| [Update Contact Person](actions/update-contact-person.md) | update | Updates a contact person in Megaventory using a record action. |

### Inventory Level

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Levels](actions/list-inventory-levels.md) | read | Retrieves inventory level records from Megaventory. |
| [Update Inventory Levels](actions/update-inventory-levels.md) | update | Updates inventory levels in Megaventory. |

### Inventory Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Locations](actions/list-inventory-locations.md) | read | Retrieves inventory location records from Megaventory. |
| [Update Inventory Location](actions/update-inventory-location.md) | update | Updates an inventory location in Megaventory using a record action. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves existing product records from Megaventory. |
| [Update Product](actions/update-product.md) | update | Updates a product in Megaventory using a record action. |

### Product Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Categories](actions/list-product-categories.md) | read | Retrieves product category records from Megaventory. |
| [Update Product Category](actions/update-product-category.md) | update | Updates a product category in Megaventory using a record action. |

### Product Client

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Clients](actions/list-product-clients.md) | read | Retrieves product client links from Megaventory. |
| [Update Product Client](actions/update-product-client.md) | update | Updates a product client link in Megaventory using a record action. |

### Product Price

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Pricing](actions/get-product-pricing.md) | read | Retrieves pricing for a product from Megaventory. |

### Product Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Suppliers](actions/list-product-suppliers.md) | read | Retrieves product supplier links from Megaventory. |
| [Update Product Supplier](actions/update-product-supplier.md) | update | Updates a product supplier link in Megaventory using a record action. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Purchase Orders](actions/bulk-update-purchase-orders.md) | update | Updates purchase orders in Megaventory in bulk. |
| [Cancel Purchase Order](actions/cancel-purchase-order.md) | update | Cancels a purchase order in Megaventory. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase order records from Megaventory. |
| [Update Purchase Order](actions/update-purchase-order.md) | update | Updates a purchase order in Megaventory using a record action. |

### Sales Order

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Sales Orders](actions/bulk-update-sales-orders.md) | update | Updates sales orders in Megaventory in bulk. |
| [Cancel Sales Order](actions/cancel-sales-order.md) | update | Cancels a sales order in Megaventory. |
| [List Sales Orders](actions/list-sales-orders.md) | read | Retrieves sales order records from Megaventory. |
| [Update Sales Order](actions/update-sales-order.md) | update | Updates a sales order in Megaventory using a record action. |

### Sales Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Sales Quotes](actions/bulk-update-sales-quotes.md) | update | Updates sales quotes in Megaventory in bulk. |
| [List Sales Quotes](actions/list-sales-quotes.md) | read | Retrieves sales quote records from Megaventory. |
| [Update Sales Quote](actions/update-sales-quote.md) | update | Updates a sales quote in Megaventory using a record action. |

### Supplier Or Client

| Action | Operation | Description |
| --- | --- | --- |
| [List Suppliers and Clients](actions/list-suppliers-and-clients.md) | read | Retrieves supplier and client records from Megaventory. |
| [Update Supplier or Client](actions/update-supplier-or-client.md) | update | Updates a supplier or client in Megaventory using a record action. |

### Supplier Stock

| Action | Operation | Description |
| --- | --- | --- |
| [List Supplier Stock](actions/list-supplier-stock.md) | read | Retrieves supplier stock records from Megaventory. |
| [Update Supplier Stock](actions/update-supplier-stock.md) | update | Updates supplier stock in Megaventory using a record action. |

