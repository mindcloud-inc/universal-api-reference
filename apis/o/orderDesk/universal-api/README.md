# <img src="https://images.mindcloud.co/apps/icons/order-desk_1774035193710.png" alt="Order Desk logo" width="28" height="28"> Order Desk: Universal API

Manage orders, inventory, and shipments in Order Desk

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/orderDesk/latest
- **Category:** Commerce
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.orderdesk.com/
- **Vendor API docs:** https://apidocs.orderdesk.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Store Settings](actions/get-store-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orderDesk/actions/get-store-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Inventory Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inventory Item](actions/create-inventory-item.md) | create | Creates a new inventory item in Order Desk. |
| [Delete Inventory Item](actions/delete-inventory-item.md) | delete | Deletes an existing inventory item from Order Desk. |
| [Get Inventory Item](actions/get-inventory-item.md) | read | Retrieves an inventory item from Order Desk. |
| [List Inventory Items](actions/list-inventory-items.md) | read | Retrieves inventory items from Order Desk. |
| [Update Inventory Item](actions/update-inventory-item.md) | update | Updates an existing inventory item in Order Desk. |
| [Update Multiple Inventory Items](actions/update-multiple-inventory-items.md) | update | Updates multiple inventory items in Order Desk. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in Order Desk. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Order Desk. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Order Desk. |

### Order Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Item](actions/get-order-item.md) | read | Retrieves an order item from Order Desk. |
| [List Order Items](actions/list-order-items.md) | read | Retrieves order items from Order Desk. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Multiple Shipments](actions/create-multiple-shipments.md) | create | Creates multiple shipments in Order Desk. |
| [Create Shipment](actions/create-shipment.md) | create | Creates a new shipment in Order Desk. |
| [Delete Shipment](actions/delete-shipment.md) | delete | Deletes an existing shipment from Order Desk. |
| [Get Shipment](actions/get-shipment.md) | read | Retrieves a shipment from Order Desk. |
| [List Shipments](actions/list-shipments.md) | read | Retrieves shipments from Order Desk. |
| [Update Shipment](actions/update-shipment.md) | update | Updates an existing shipment in Order Desk. |

### Store

| Action | Operation | Description |
| --- | --- | --- |
| [Get Store Settings](actions/get-store-settings.md) | read | Retrieves store settings from Order Desk. |

