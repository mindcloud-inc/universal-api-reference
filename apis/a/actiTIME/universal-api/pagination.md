# actiTIME Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model actiTIME expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/list-customer-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## actiTIME actions that support pagination

- [List Customer Comments](actions/list-customer-comments.md)
- [List Customers](actions/list-customers.md)
- [List Departments](actions/list-departments.md)
- [List Leave Types](actions/list-leave-types.md)
- [List Project Comments](actions/list-project-comments.md)
- [List Projects](actions/list-projects.md)
- [List Task Comments](actions/list-task-comments.md)
- [List Tasks](actions/list-tasks.md)
- [List Time Zone Groups](actions/list-time-zone-groups.md)
- [List Types of Work](actions/list-types-of-work.md)
- [List Users](actions/list-users.md)
- [List Workflow Statuses](actions/list-workflow-statuses.md)
