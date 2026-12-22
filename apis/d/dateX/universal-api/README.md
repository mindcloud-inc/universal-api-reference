# <img src="https://images.mindcloud.co/apps/icons/datex-icon-set-v3_1764886175970.jpeg" alt="DateX (Legacy) logo" width="28" height="28"> DateX (Legacy): Universal API

DateX connects to Wavelength/SKU warehouse and fulfillment APIs for read-only operational data such as sales orders, shipments, inventory, materials, carriers, owners, and warehouses.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dateX/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://datexcorp.com/
- **Vendor API docs:** https://sku-mindcloud-api.wavelength.host/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Echo Test](actions/echo-test.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateX/actions/echo-test/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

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
| [Save Shipping Label](actions/save-shipping-label.md) | create |  |

### Owner

| Action | Operation | Description |
| --- | --- | --- |
| [List Owners](actions/list-owners.md) | read |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Update Materials](actions/update-materials.md) | update |  |

### Sales Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Orders](actions/list-sales-orders.md) | read |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Order](actions/create-sales-order.md) | create |  |

### Salesorder

| Action | Operation | Description |
| --- | --- | --- |
| [Update Sales Order](actions/update-sales-order.md) | update |  |

### Shipmen

| Action | Operation | Description |
| --- | --- | --- |
| [Update sale order shipment containers](actions/update-sale-order-shipment-containers.md) | update | Just the markup value, status gets updated automatically |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Shipments](actions/list-sales-shipments.md) | read |  |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [Update Shipment](actions/update-shipment.md) | update |  |

### Shipping Detail

| Action | Operation | Description |
| --- | --- | --- |
| [List Shipping Details](actions/list-shipping-details.md) | read |  |

### Warehouse

| Action | Operation | Description |
| --- | --- | --- |
| [List Warehouses](actions/list-warehouses.md) | read |  |

