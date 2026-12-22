# Microsoft 365 Planner Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Microsoft 365 Planner expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Planner/actions/list-group-plans/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "9b1f3c7a-1234-4abc-9def-123456789abc"
  },
  "limit": 25,
  "offset": 0
}'
```

## Microsoft 365 Planner actions that support pagination

- [List Group Plans](actions/list-group-plans.md)
- [List Groups](actions/list-groups.md)
- [List My Plans](actions/list-my-plans.md)
- [List Plan Tasks](actions/list-plan-tasks.md)
