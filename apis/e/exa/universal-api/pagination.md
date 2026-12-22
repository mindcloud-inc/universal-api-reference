# Exa Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Exa expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exa/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Exa actions that support pagination

- [List Events](actions/list-events.md)
- [List Imports](actions/list-imports.md)
- [List Monitor Runs](actions/list-monitor-runs.md)
- [List Monitors](actions/list-monitors.md)
- [List Webhooks](actions/list-webhooks.md)
- [List Webset Items](actions/list-webset-items.md)
- [List Websets](actions/list-websets.md)
