# <img src="https://images.mindcloud.co/apps/icons/s-osinventory_1773936725056.png" alt="SOS Inventory logo" width="28" height="28"> SOS Inventory: Universal API

Manage inventory, sales orders, purchasing, and manufacturing

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sOSInventory/latest
- **Category:** Commerce
- **Actions:** 47
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sosinventory.com
- **Vendor API docs:** https://developer.sosinventory.com/apidoc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Locations](actions/list-locations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sOSInventory/actions/list-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (47)

### Adjustment

| Action | Operation | Description |
| --- | --- | --- |
| [List Adjustments](actions/list-adjustments.md) | read |  |

### Builds

| Action | Operation | Description |
| --- | --- | --- |
| [List Builds](actions/list-builds.md) | read |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a customer in SOS Inventory. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from SOS Inventory. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from SOS Inventory. |
| [List Shipments](actions/list-shipments.md) | read | Retrieves shipments from SOS Inventory. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in SOS Inventory. |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create | Creates an estimate in SOS Inventory. |
| [Get Estimate](actions/get-estimate.md) | read | Retrieves an estimate from SOS Inventory. |
| [List Estimates](actions/list-estimates.md) | read | Retrieves estimates from SOS Inventory. |
| [Update Estimate](actions/update-estimate.md) | update | Updates an existing estimate in SOS Inventory. |

### Goods Receipts

| Action | Operation | Description |
| --- | --- | --- |
| [List Item Receipts](actions/list-item-receipts.md) | read | Retrieves item receipts from SOS Inventory. |

### Inventory Transfers

| Action | Operation | Description |
| --- | --- | --- |
| [List Transfers](actions/list-transfers.md) | read | Retrieves transfers from SOS Inventory. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates an invoice in SOS Inventory. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from SOS Inventory. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from SOS Inventory. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in SOS Inventory. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create | Creates an item in SOS Inventory. |
| [Get Item](actions/get-item.md) | read | Retrieves an item from SOS Inventory. |
| [List Items](actions/list-items.md) | read | Retrieves items from SOS Inventory. |
| [Update Item](actions/update-item.md) | update | Updates an existing item in SOS Inventory. |

### Item Receipts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Receipt](actions/get-item-receipt.md) | read |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read | Retrieves locations from SOS Inventory. |

### Lot

| Action | Operation | Description |
| --- | --- | --- |
| [List Lots](actions/list-lots.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transfer](actions/create-transfer.md) | create | Creates a transfer in SOS Inventory. |
| [Get Transfer](actions/get-transfer.md) | read | Retrieves a transfer from SOS Inventory. |
| [Update Transfer](actions/update-transfer.md) | update | Updates an existing transfer in SOS Inventory. |

### Pick Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [List Pick Tickets](actions/list-pick-tickets.md) | read |  |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Order](actions/create-purchase-order.md) | create | Creates a purchase order in SOS Inventory. |
| [Get Purchase Order](actions/get-purchase-order.md) | read | Retrieves a purchase order from SOS Inventory. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase orders from SOS Inventory. |
| [Update Purchase Order](actions/update-purchase-order.md) | update | Updates an existing purchase order in SOS Inventory. |

### Return To Vendor

| Action | Operation | Description |
| --- | --- | --- |
| [List Returns to Vendors](actions/list-returns-to-vendors.md) | read |  |

### Returns

| Action | Operation | Description |
| --- | --- | --- |
| [List Returns](actions/list-returns.md) | read |  |

### Sales Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Order](actions/create-sales-order.md) | create | Creates a sales order in SOS Inventory. |
| [Get Sales Order](actions/get-sales-order.md) | read | Retrieves a sales order from SOS Inventory. |
| [List Sales Orders](actions/list-sales-orders.md) | read | Retrieves sales orders from SOS Inventory. |
| [Update Sales Order](actions/update-sales-order.md) | update | Updates an existing sales order in SOS Inventory. |

### Sales Receipts

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Receipts](actions/list-sales-receipts.md) | read |  |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipment](actions/create-shipment.md) | create | Creates a shipment in SOS Inventory. |
| [Get Shipment](actions/get-shipment.md) | read | Retrieves a shipment from SOS Inventory. |
| [Update Shipment](actions/update-shipment.md) | update | Updates an existing shipment in SOS Inventory. |

### Vendor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vendor](actions/create-vendor.md) | create | Creates a vendor in SOS Inventory. |
| [Get Vendor](actions/get-vendor.md) | read | Retrieves a vendor from SOS Inventory. |
| [List Vendors](actions/list-vendors.md) | read | Retrieves vendors from SOS Inventory. |
| [Update Vendor](actions/update-vendor.md) | update | Updates an existing vendor in SOS Inventory. |

### Work Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Work Orders](actions/list-work-orders.md) | read |  |

