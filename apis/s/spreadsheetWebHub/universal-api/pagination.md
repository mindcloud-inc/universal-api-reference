# SpreadsheetWeb Hub Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model SpreadsheetWeb Hub expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spreadsheetWebHub/actions/list-applications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "onlyPublishedWithDatabases": true
  },
  "limit": 25,
  "offset": 0
}'
```

## SpreadsheetWeb Hub actions that support pagination

- [List Applications](actions/list-applications.md)
- [List Data Share Links](actions/list-data-share-links.md)
- [List Tags](actions/list-tags.md)
- [List Users](actions/list-users.md)
- [List Workspace Invites](actions/list-workspace-invites.md)
