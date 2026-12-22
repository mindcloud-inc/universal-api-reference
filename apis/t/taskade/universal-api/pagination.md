# Taskade Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Taskade expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taskade/actions/list-folder-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "folderId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Taskade actions that support pagination

- [List Folder Agents](actions/list-folder-agents.md)
- [List Folder Media Files](actions/list-folder-media-files.md)
- [List Folder Project Templates](actions/list-folder-project-templates.md)
- [List My Projects](actions/list-my-projects.md)
- [List Project Members](actions/list-project-members.md)
