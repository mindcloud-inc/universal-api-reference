# <img src="https://images.mindcloud.co/apps/icons/1653088104020_1770141968405.jpeg" alt="Extensiv Order Manager logo" width="28" height="28"> Extensiv Order Manager: Universal API

Extensiv Order Manager, formerly Skubana, manages ecommerce orders, shipments, inventory, listings, and fulfillment operations through the Order Manager API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/extensiv/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.extensiv.com/extensiv-order-manager
- **Vendor API docs:** https://documentation.skubana.com/pages/order-manager.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Orders](actions/list-orders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (8)

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Listings](actions/list-product-listings.md) | read | Retrieves product listings from Extensiv Order Manager. |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates orders in Extensiv Order Manager. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Extensiv Order Manager. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Extensiv Order Manager. |
| [Update Orders](actions/update-orders.md) | create | Updates orders in Extensiv Order Manager. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Create External Shipment](actions/create-external-shipment.md) | create | Creates an external shipment in Extensiv Order Manager. |
| [Create Standard Shipment](actions/create-standard-shipment.md) | create | Creates a standard shipment in Extensiv Order Manager. |
| [List Shipments](actions/list-shipments.md) | read | Retrieves shipments from Extensiv Order Manager. |

