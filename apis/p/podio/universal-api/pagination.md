# Podio Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Podio expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podio/actions/list-comments-on-object/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "item",
    "id": "12345"
  },
  "limit": 25,
  "offset": 0
}'
```

## Podio actions that support pagination

- [List Comments on Object](actions/list-comments-on-object.md)
- [List Tasks](actions/list-tasks.md)
- [Search in Application v2](actions/search-in-application-v2.md)
- [Search in Space v2](actions/search-in-space-v2.md)
