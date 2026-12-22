# <img src="https://images.mindcloud.co/apps/icons/disco-1759423730800_1776796876668.png" alt="Rithum DSCO logo" width="28" height="28"> Rithum DSCO: Universal API

Rithum DSCO provides commerce operations APIs for suppliers and retailers to manage orders, inventory, catalog data, shipments, invoices, returns, warehouses, trading partners, conversations, shipping labels, and related marketplace workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rithumDSCOV2/latest
- **Category:** Commerce
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.rithum.com/
- **Vendor API docs:** https://api.dsco.io/doc/v3/reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Connection](actions/test-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rithumDSCOV2/actions/test-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Assortment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Assortment](actions/create-assortment.md) | create | Creates an assortment in Rithum DSCO. |
| [Delete Assortment](actions/delete-assortment.md) | delete | Deletes an assortment from Rithum DSCO. |
| [Get Assortment](actions/get-assortment.md) | read | Retrieves an assortment from Rithum DSCO. |
| [List Assortments](actions/get-assortments.md) | read | Lists assortments in Rithum DSCO. |
| [Update Assortment](actions/update-assortment.md) | update | Updates an assortment in Rithum DSCO. |

### Catalog Change Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catalog Change Log](actions/get-catalog-change-log.md) | read | Retrieves the catalog change log from Rithum DSCO. |

### Catalog Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catalog Object](actions/get-catalog-by-id.md) | read | Retrieves a catalog item from Rithum DSCO. |
| [Update Catalog Small Batch](actions/update-catalog-small-batch.md) | update | Updates catalog items in a small batch in Rithum DSCO. |

### Connection Test

| Action | Operation | Description |
| --- | --- | --- |
| [Test Connection](actions/test-connection.md) | read | Retrieves a hello-world response from Rithum DSCO. |

### Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventory Object](actions/get-inventory-by-id.md) | read | Retrieves an inventory record from Rithum DSCO. |
| [Update Single Inventory](actions/single-item.md) | update | Updates a single inventory record in Rithum DSCO. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice Small Batch](actions/create-invoice-small-batch.md) | create |  |
| [Get Invoice](actions/get-invoice-by-id.md) | read | Retrieves an invoice from Rithum DSCO. |
| [Create Invoice](actions/single-invoice.md) | create | Creates an invoice in Rithum DSCO. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Acknowledge Orders](actions/acknowledge-orders.md) | update | Acknowledges orders in Rithum DSCO. |
| [Create Order](actions/create-order.md) | create | Creates an order in Rithum DSCO. |
| [Get Order](actions/get-order-by-id.md) | read | Retrieves an order from Rithum DSCO. |
| [List Orders](actions/list-orders.md) | read | Lists orders in Rithum DSCO. |

### Order Change Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Change Log](actions/get-order-change-log.md) | read | Retrieves the order change log from Rithum DSCO. |

### Order Item

| Action | Operation | Description |
| --- | --- | --- |
| [Acknowledge Order Items](actions/acknowledge-order-items.md) | update | Acknowledges order items in Rithum DSCO. |
| [Cancel Order Item](actions/cancel-order-item.md) | update | Cancels an order item in Rithum DSCO. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipment Small Batch](actions/create-shipment-small-batch.md) | create |  |
| [Create Shipment](actions/single-shipment.md) | create | Creates a shipment in Rithum DSCO. |

### Warehouse

| Action | Operation | Description |
| --- | --- | --- |
| [Get Warehouses](actions/get-warehouses.md) | read | Lists warehouses in Rithum DSCO. |

