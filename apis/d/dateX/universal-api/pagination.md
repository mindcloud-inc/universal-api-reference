# DateX (Legacy) Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model DateX (Legacy) expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateX/actions/list-available-inventory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "warehouse": "string",
    "filters.project": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## DateX (Legacy) actions that support pagination

- [List Available Inventory](actions/list-available-inventory.md)
- [List Inventory](actions/list-inventory.md)
- [List Owners](actions/list-owners.md)
- [List Sales Orders](actions/list-sales-orders.md)
- [List Sales Shipments](actions/list-sales-shipments.md)
- [List Shipping Details](actions/list-shipping-details.md)
- [List Warehouses](actions/list-warehouses.md)
