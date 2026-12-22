# Rithum for Brands Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Rithum for Brands expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rithumForBrands/actions/list-order-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderID": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Rithum for Brands actions that support pagination

- [List Order Items](actions/list-order-items.md)
- [List Orders](actions/list-orders.md)
- [List Products](actions/list-products.md)
- [List Profiles](actions/list-profiles.md)
- [List Sites](actions/list-sites.md)
