# <img src="https://images.mindcloud.co/apps/icons/faire-icon_1782393384155.png" alt="Faire logo" width="28" height="28"> Faire: Universal API

Faire through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/Faire/latest
- **Category:** Commerce
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://faire.github.io/external-api-docs/#introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Orders](actions/list-orders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/Faire/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (5)

### Inventory Levels

| Action | Operation | Description |
| --- | --- | --- |
| [Get product inventory by SKUs](actions/get-product-inventory-by-skus.md) | read |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Add Shipments to Order](actions/add-shipments-to-order.md) | create |  |
| [List a single Order](actions/list-a-single-order.md) | read |  |
| [List Orders](actions/list-orders.md) | read |  |
| [Update inventory by SKUs](actions/update-inventory.md) | read |  |

