# <img src="https://images.mindcloud.co/apps/icons/shipbob-icon_1782394422728.svg" alt="ShipBob logo" width="28" height="28"> ShipBob: Universal API

ShipBob through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shipbob/latest
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Inventory Levels by Location](actions/list-inventory-levels-by-location.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipbob/actions/list-inventory-levels-by-location/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (16)

### Inventories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventory Level](actions/get-inventory-level.md) | read |  |
| [List Inventory Levels by Location](actions/list-inventory-levels-by-location.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fulfillment Centers](actions/get-fulfillment-centers.md) | read |  |
| [Get Multiple Products](actions/get-multiple-products.md) | read |  |
| [Get Multiple Warehouse Receiving Orders](actions/get-multiple-warehouse-receiving-orders.md) | read |  |
| [Get Warehouse Receiving Order](actions/get-warehouse-receiving-order.md) | read |  |
| [Get Warehouse Receivng Order Boxes](actions/get-warehouse-receivng-order-boxes.md) | read |  |
| [List Inventory Items](actions/list-inventory-items.md) | read |  |
| [Post Product](actions/post-product.md) | create |  |
| [Post Warehouse Receiving Order](actions/post-warehouse-receiving-order.md) | create |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read |  |

### Return Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Return Order](actions/create-return-order.md) | create |  |
| [Edit Return Order](actions/edit-return-order.md) | update |  |
| [Get Return Order](actions/get-return-order.md) | read |  |
| [List Return Orders](actions/list-return-orders.md) | read |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Orders](actions/get-orders.md) | read |  |

