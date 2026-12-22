# <img src="https://images.mindcloud.co/apps/icons/fiddle_1775491707534.png" alt="Fiddle logo" width="28" height="28"> Fiddle: Universal API

Manage inventory, manufacturing, orders, and supply chain operations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fiddle/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fiddle.io/
- **Vendor API docs:** https://fiddle.io/rest/api/v2/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Inventory Types](actions/list-inventory-types.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/list-inventory-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Fiddle. |
| [Find Customer by ID](actions/find-customer-by-id.md) | read | Finds a customer in Fiddle by ID. |
| [List Customers](actions/list-customers.md) | read | Retrieves customer records from the Fiddle account. |

### Inventory Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Items](actions/list-inventory-items.md) | read | Retrieves inventory item records from Fiddle. |

### Inventory Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Locations](actions/list-inventory-locations.md) | read | Retrieves inventory location records from Fiddle. |

### Inventory Lot

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Lots](actions/list-inventory-lots.md) | read | Retrieves inventory lot records from Fiddle. |
| [List Quarantined Lots](actions/list-quarantined-lots.md) | read | Retrieves quarantined inventory lots from Fiddle. |

### Inventory Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Types](actions/list-inventory-types.md) | read | Retrieves inventory type records from Fiddle. |

### Measurement Unit

| Action | Operation | Description |
| --- | --- | --- |
| [List Measurement Units](actions/list-measurement-units.md) | read | Retrieves measurement unit records from Fiddle. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Order](actions/create-purchase-order.md) | create | Creates a new purchase order in Fiddle. |
| [Find Purchase Order by ID](actions/find-purchase-order-by-id.md) | read | Finds a purchase order in Fiddle by ID. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase order records from Fiddle. |
| [Update Purchase Order](actions/update-purchase-order.md) | update | Updates an existing purchase order in Fiddle. |

### Sales Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Orders](actions/list-sales-orders.md) | read | Retrieves sales order records from Fiddle. |

### Sales Order Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Order Items](actions/list-sales-order-items.md) | read | Retrieves sales order items from Fiddle. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Create Supplier](actions/create-supplier.md) | create | Creates a new supplier in Fiddle. |
| [Find Supplier by ID](actions/find-supplier-by-id.md) | read | Finds a supplier in Fiddle by ID. |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves supplier records from the Fiddle account. |
| [Update Supplier](actions/update-supplier.md) | update | Updates an existing supplier in Fiddle. |

### Work Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Work Orders](actions/list-work-orders.md) | read | Retrieves work order records from Fiddle. |

