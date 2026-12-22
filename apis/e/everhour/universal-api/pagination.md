# Everhour Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Everhour expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/everhour/actions/list-project-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Everhour actions that support pagination

- [List Project Tasks](actions/list-project-tasks.md)
- [List Project Time Records](actions/list-project-time-records.md)
- [List Task Time Records](actions/list-task-time-records.md)
- [List Time Records](actions/list-time-records.md)
- [List User Time Records](actions/list-user-time-records.md)
