# Farmbrite Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Farmbrite expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/farmbrite/actions/list-animals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Farmbrite actions that support pagination

- [List animals](actions/list-animals.md)
- [List contacts](actions/list-contacts.md)
- [List orders](actions/list-orders.md)
- [List plots](actions/list-plots.md)
- [List products](actions/list-products.md)
- [List tasks](actions/list-tasks.md)
- [List tools](actions/list-tools.md)
- [List transactions](actions/list-transactions.md)
