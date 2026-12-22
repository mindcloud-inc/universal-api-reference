# <img src="https://images.mindcloud.co/apps/icons/shipday_1774018701306.png" alt="Shipday logo" width="28" height="28"> Shipday: Universal API

Manage Shipday delivery orders, carriers, and delivery status

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shipday/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.shipday.com
- **Vendor API docs:** https://docs.shipday.com/reference/shipday-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Active Orders](actions/list-active-orders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipday/actions/list-active-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Availability](actions/availability.md) | read | Checks on-demand service availability in Shipday. |

### Carrier

| Action | Operation | Description |
| --- | --- | --- |
| [Add Carrier](actions/add-carrier.md) | create | Creates a new carrier in Shipday. |
| [List Carriers](actions/list-carriers.md) | read | Retrieves all available carriers from Shipday. |

### Delivery Progress

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Order Delivery Progress](actions/retrieve-order-delivery-progress.md) | read | Retrieves order delivery progress from Shipday. |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Estimate](actions/get-estimate.md) | read | Retrieves an estimate from Shipday for an order. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Order to Driver](actions/assign-order-to-driver.md) | update | Assigns an existing order to a driver in Shipday. |
| [Create Order](actions/create-order.md) | create | Creates a new delivery order in Shipday. |
| [Delete Order](actions/delete-order.md) | delete | Deletes an existing order from Shipday. |
| [List Active Orders](actions/list-active-orders.md) | read | Retrieves active orders from Shipday. |
| [Retrieve Order Details](actions/retrieve-order-details.md) | read | Retrieves order details from Shipday. |
| [Search Delivery Orders](actions/search-delivery-orders.md) | read | Finds delivery orders in Shipday by query filters. |
| [Set Order Ready to Pickup](actions/set-order-ready-to-pickup.md) | update | Marks an existing order ready for pickup in Shipday. |
| [Unassign Order from Driver](actions/unassign-order-from-driver.md) | update | Unassigns an existing order from a driver in Shipday. |
| [Update Order Status](actions/update-order-status.md) | update | Updates an existing order status in Shipday. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [List Services](actions/list-services.md) | read | Retrieves all available services from Shipday. |

