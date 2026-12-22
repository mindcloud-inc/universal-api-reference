# Stockpilot Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Stockpilot expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/list-inventory-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Stockpilot actions that support pagination

- [List Inventory Items](actions/list-inventory-items.md)
- [List Orders](actions/list-orders.md)
- [List Products](actions/list-products.md)
- [List Sales Channels](actions/list-sales-channels.md)
- [List Warehouse Items](actions/list-warehouse-items.md)
- [List Warehouses](actions/list-warehouses.md)
