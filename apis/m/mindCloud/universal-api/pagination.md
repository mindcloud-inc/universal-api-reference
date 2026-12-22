# MindCloud Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model MindCloud expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindCloud/actions/list-all-runs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## MindCloud actions that support pagination

- [List All Runs](actions/list-all-runs.md)
- [List All Workflow Steps](actions/list-all-workflow-steps.md)
- [List Failed Runs](actions/list-failed-runs.md)
- [List Hourly Workflow Activity](actions/list-hourly-workflow-activity.md)
- [List Run Operations](actions/list-run-operations.md)
- [List Workflow Activity](actions/list-workflow-activity.md)
- [List Workflow Runs](actions/list-workflow-runs.md)
