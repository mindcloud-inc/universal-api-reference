# WebWork Time Tracker Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model WebWork Time Tracker expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webWorkTimeTracker/actions/list-contracts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## WebWork Time Tracker actions that support pagination

- [List Contracts](actions/list-contracts.md)
- [List Expenses](actions/list-expenses.md)
- [List Leaves](actions/list-leaves.md)
- [List Members](actions/list-members.md)
- [List Projects](actions/list-projects.md)
- [List Tasks](actions/list-tasks.md)
- [List Time Entries](actions/list-time-entries.md)
- [List Time Requests](actions/list-time-requests.md)
- [List Timesheets](actions/list-timesheets.md)
- [List Workspaces](actions/list-workspaces.md)
