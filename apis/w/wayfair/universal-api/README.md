# <img src="https://images.mindcloud.co/apps/icons/wayfair-icon_1782394711224.jpg" alt="Wayfair logo" width="28" height="28"> Wayfair: Universal API

Wayfair through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wayfair/latest
- **Category:** Commerce
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://developer.wayfair.io/posts/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Bill of Lading](actions/get-bill-of-lading.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wayfair/actions/get-bill-of-lading/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "purchaseOrderNumber": "string"
  }
}'
```

## Actions (14)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [GraphQL](actions/graph-ql.md) | create |  |

### Bills

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bill of Lading](actions/get-bill-of-lading.md) | read |  |

### Inventory Items

| Action | Operation | Description |
| --- | --- | --- |
| [Update Item List Inventory](actions/update-inventory-list.md) | update |  |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Packing Slip](actions/get-packing-slip.md) | read |  |
| [Get Shipping Label](actions/get-shipping-label.md) | read |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Order](actions/accept-order.md) | update |  |
| [Acknowledge Castle Gate Order](actions/acknowledge-castle-gate-order.md) | update |  |
| [Get CastleGate Orders](actions/get-castle-gate-orders.md) | read |  |
| [Get Dropship Orders](actions/get-dropship-orders.md) | read |  |
| [Register Order](actions/register-order.md) | update | Register purchase order items for shipment |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [test](actions/test.md) | read |  |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [Acknowledge CastleGate Shipping Advice](actions/acknowledge-castle-gate-shipping-advice.md) | update |  |
| [Get CastleGate Orders Shipping Advice](actions/get-castle-gate-shipping-advice.md) | read |  |
| [Send Shipment Notice](actions/send-shipment-notice.md) | update |  |

