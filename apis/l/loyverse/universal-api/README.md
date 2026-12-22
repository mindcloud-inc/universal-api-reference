# <img src="https://images.mindcloud.co/apps/icons/images-4_1773421937523.png" alt="Loyverse logo" width="28" height="28"> Loyverse: Universal API

Loyverse: Manage retail items, inventory, receipts, and customers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/loyverse/latest
- **Category:** Commerce
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://loyverse.com
- **Vendor API docs:** https://developer.loyverse.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Items](actions/list-items.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loyverse/actions/list-items/run" \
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

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Category](actions/create-or-update-category.md) | update | Creates or updates a category in Loyverse. |
| [Delete Category](actions/delete-category.md) | delete | Deletes an existing category from Loyverse. |
| [Get Category](actions/get-category.md) | read | Retrieves a category record from Loyverse. |
| [List Categories](actions/list-categories.md) | read | Retrieves category records from the Loyverse catalog. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Customer](actions/create-or-update-customer.md) | update | Creates or updates a customer in Loyverse. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from Loyverse. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer record from Loyverse. |
| [List Customers](actions/list-customers.md) | read | Retrieves customer records from the Loyverse database. |

### Inventory Level

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Update Inventory Levels](actions/batch-update-inventory-levels.md) | update | Updates inventory levels in batch in Loyverse. |
| [List Inventory Levels](actions/list-inventory-levels.md) | read | Retrieves current inventory levels from Loyverse. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Item](actions/create-or-update-item.md) | update | Creates or updates an item in Loyverse. |
| [Delete Item](actions/delete-item.md) | delete | Deletes an existing item from Loyverse. |
| [Get Item](actions/get-item.md) | read | Retrieves an item record from Loyverse. |
| [List Items](actions/list-items.md) | read | Retrieves item records from the Loyverse catalog. |

### Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Receipt](actions/create-sales-receipt.md) | create | Creates a new sales receipt in Loyverse. |
| [Get Receipt](actions/get-receipt.md) | read | Retrieves a sales receipt from Loyverse. |
| [List Receipts](actions/list-receipts.md) | read | Retrieves sales receipt records from Loyverse. |

### Refund Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Create Refund Receipt](actions/create-refund-receipt.md) | create | Creates a refund receipt in Loyverse. |

### Shift

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shift](actions/get-shift.md) | read | Retrieves a shift record from Loyverse. |
| [List Shifts](actions/list-shifts.md) | read | Retrieves shift records from the Loyverse account. |

### Store

| Action | Operation | Description |
| --- | --- | --- |
| [Get Store](actions/get-store.md) | read | Retrieves a store record from Loyverse. |
| [List Stores](actions/list-stores.md) | read | Retrieves store records from the Loyverse account. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Supplier](actions/create-or-update-supplier.md) | update | Creates or updates a supplier in Loyverse. |
| [Delete Supplier](actions/delete-supplier.md) | delete | Deletes an existing supplier from Loyverse. |
| [Get Supplier](actions/get-supplier.md) | read | Retrieves a supplier record from Loyverse. |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves supplier records from the Loyverse account. |

### Variant

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Variant](actions/create-or-update-variant.md) | update | Creates or updates a product variant in Loyverse. |
| [Delete Variant](actions/delete-variant.md) | delete | Deletes an existing product variant from Loyverse. |
| [Get Variant](actions/get-variant.md) | read | Retrieves a product variant from Loyverse. |
| [List Variants](actions/list-variants.md) | read | Retrieves product variant records from Loyverse. |

