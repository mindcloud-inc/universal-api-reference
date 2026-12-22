# <img src="https://images.mindcloud.co/apps/icons/date-x_1776878914960.png" alt="DateX logo" width="28" height="28"> DateX: Universal API

DateX connects to Wavelength/SKU warehouse and fulfillment APIs for read-only operational data such as sales orders, shipments, inventory, materials, carriers, owners, and warehouses.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dateXNew/latest
- **Category:** Commerce
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.datexcorp.com/
- **Vendor API docs:** https://sku-mindcloud-api.wavelength.host/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Echo Test](actions/echo-test.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/echo-test/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Available Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Inventory](actions/list-available-inventory.md) | read |  |

### Carrier

| Action | Operation | Description |
| --- | --- | --- |
| [List Carriers](actions/list-carriers.md) | read |  |

### Echo

| Action | Operation | Description |
| --- | --- | --- |
| [Echo Test](actions/echo-test.md) | read |  |

### Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory](actions/list-inventory.md) | read |  |

### Material

| Action | Operation | Description |
| --- | --- | --- |
| [List Materials](actions/list-materials.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Authorize](actions/authorize.md) | create |  |

### Owner

| Action | Operation | Description |
| --- | --- | --- |
| [List Owners](actions/list-owners.md) | read |  |

### Sales Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Orders](actions/create-sales-orders.md) | create |  |
| [List Sales Orders](actions/list-sales-orders.md) | read |  |
| [Update Sales Orders](actions/update-sales-orders.md) | update |  |

### Sales Order Line

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Order Lines](actions/create-sales-order-lines.md) | create |  |
| [Update Sales Order Lines](actions/update-sales-order-lines.md) | update |  |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Shipments](actions/list-sales-shipments.md) | read |  |
| [Update Shipment Markup Cost](actions/update-shipment-markup-cost.md) | update |  |

### Shipment Transmission

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Shipment Transmissions](actions/delete-shipment-transmissions.md) | delete |  |

### Shipping Detail

| Action | Operation | Description |
| --- | --- | --- |
| [List Shipping Details](actions/list-shipping-details.md) | read |  |
| [Update Shipping Details](actions/update-shipping-details.md) | update |  |

### Warehouse

| Action | Operation | Description |
| --- | --- | --- |
| [List Warehouses](actions/list-warehouses.md) | read |  |

