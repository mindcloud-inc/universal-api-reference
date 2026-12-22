# Testmo Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Testmo expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testmo/actions/list-automation-runs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## Testmo actions that support pagination

- [List Automation Runs](actions/list-automation-runs.md)
- [List Automation Sources](actions/list-automation-sources.md)
- [List Case Attachments](actions/list-case-attachments.md)
- [List Cases](actions/list-cases.md)
- [List Folders](actions/list-folders.md)
- [List Milestones](actions/list-milestones.md)
- [List Project Users](actions/list-project-users.md)
- [List Projects](actions/list-projects.md)
- [List Runs](actions/list-runs.md)
- [List Sessions](actions/list-sessions.md)
- [List Users](actions/list-users.md)
