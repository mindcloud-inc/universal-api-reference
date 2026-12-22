# Voog Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Voog expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voog/actions/list-articles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Voog actions that support pagination

- [List Articles](actions/list-articles.md)
- [List Assets](actions/list-assets.md)
- [List Categories](actions/list-categories.md)
- [List My Sites](actions/list-my-sites.md)
- [List Orders](actions/list-orders.md)
- [List Pages](actions/list-pages.md)
- [List Products](actions/list-products.md)
- [List Site Users](actions/list-site-users.md)
