# Locu Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Locu expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/locu/actions/list-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Locu actions that support pagination

- [List Activities](actions/list-activities.md)
- [List Notes](actions/list-notes.md)
- [List Projects](actions/list-projects.md)
- [List Sessions](actions/list-sessions.md)
- [List Subtasks](actions/list-subtasks.md)
- [List Tasks](actions/list-tasks.md)
- [List Webhook Deliveries](actions/list-webhook-deliveries.md)
- [List Webhooks](actions/list-webhooks.md)
