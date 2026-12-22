# <img src="https://images.mindcloud.co/apps/icons/brightpearl_1794931950356.png" alt="Brightpearl logo" width="28" height="28"> Brightpearl: Universal API

Manage orders, inventory, stock corrections, and warehouse fulfilment

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/brightpearl/latest
- **Category:** Commerce / ERP
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.brightpearl.com
- **Vendor API docs:** https://api-docs.brightpearl.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Orders](actions/list-orders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brightpearl/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (17)

### Goods-in Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Goods-In Note](actions/create-goods-in-note.md) | create |  |
| [Delete Goods-In Note](actions/delete-goods-in-note.md) | delete |  |
| [List Goods-In Notes](actions/list-goods-in-notes.md) | read |  |
| [List Goods-In Notes by ID](actions/list-goods-in-notes-by-id.md) | read |  |

### Goods-out Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Goods-Out Notes](actions/create-goods-out-notes.md) | create |  |
| [Delete Goods-Out Note](actions/delete-goods-out-note.md) | delete |  |
| [List Goods-Out Notes](actions/list-goods-out-notes.md) | read |  |
| [List Goods-Out Notes by ID](actions/list-goods-out-notes-by-id.md) | read |  |
| [Update Goods-Out Note](actions/update-goods-out-note.md) | update |  |

### Goods-out Note Event

| Action | Operation | Description |
| --- | --- | --- |
| [Add Goods-Out Note Events](actions/add-goods-out-note-events.md) | create |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create |  |
| [List Orders](actions/list-orders.md) | read |  |
| [List Orders by ID](actions/list-orders-by-id.md) | read |  |
| [Update Order](actions/update-order.md) | update |  |

### Product Availability

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Availability](actions/list-product-availability.md) | read |  |

### Stock Correction

| Action | Operation | Description |
| --- | --- | --- |
| [Create Stock Corrections](actions/create-stock-corrections.md) | create |  |
| [List Stock Corrections by ID](actions/list-stock-corrections-by-id.md) | read |  |

