# Pling Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Pling expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pling/actions/list-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Pling actions that support pagination

- [List Content](actions/list-content.md)
- [List Content By Category](actions/list-content-by-category.md)
- [List Content By User](actions/list-content-by-user.md)
- [List Content Comments](actions/list-content-comments.md)
- [List Popular Content](actions/list-popular-content.md)
- [Search Content](actions/search-content.md)
