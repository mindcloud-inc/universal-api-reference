# Better Stack Telemetry Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Better Stack Telemetry expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterStackTelemetry/actions/list-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sourceId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Better Stack Telemetry actions that support pagination

- [List Metrics](actions/list-metrics.md)
- [List Source Groups](actions/list-source-groups.md)
- [List Sources](actions/list-sources.md)
- [List Sources In Source Group](actions/list-sources-in-source-group.md)
