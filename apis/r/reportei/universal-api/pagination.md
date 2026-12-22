# Reportei Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Reportei expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reportei/actions/list-dashboards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Reportei actions that support pagination

- [List Dashboards](actions/list-dashboards.md)
- [List Integrations](actions/list-integrations.md)
- [List Metrics](actions/list-metrics.md)
- [List Projects](actions/list-projects.md)
- [List Reports](actions/list-reports.md)
- [List Templates](actions/list-templates.md)
- [List Timeline Events](actions/list-timeline-events.md)
- [List Webhooks](actions/list-webhooks.md)
