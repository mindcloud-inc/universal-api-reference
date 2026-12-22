# <img src="https://images.mindcloud.co/apps/icons/market-time_1785515137425.png" alt="MarketTime logo" width="28" height="28"> MarketTime: Universal API

Manage MarketTime orders, inventory, customers, items, and shipments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/marketTime/latest
- **Category:** Commerce
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.markettime.com/
- **Vendor API docs:** https://publicapi.markettime.com/swagger-ui/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Item Inventory](actions/get-item-inventory.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/marketTime/actions/get-item-inventory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemId": 1
  }
}'
```

## Actions (5)

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Items by Item ID](actions/list-items-by-item-id.md) | read |  |

### Item Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Inventory](actions/get-item-inventory.md) | read |  |
| [List Item Inventory](actions/list-item-inventory.md) | read |  |
| [Update Item Inventory](actions/update-item-inventory.md) | update |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Pull Orders](actions/pull-orders.md) | read |  |

