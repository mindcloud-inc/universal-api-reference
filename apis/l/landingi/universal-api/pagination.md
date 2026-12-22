# Landingi Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Landingi expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/landingi/actions/list-landing-pages-for-programmatic-process/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "processUuid": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Landingi actions that support pagination

- [List Landing Pages for Programmatic Process](actions/list-landing-pages-for-programmatic-process.md)
- [List Programmatic Processes](actions/list-programmatic-processes.md)
