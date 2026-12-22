# Mural Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Mural expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mural/actions/list-default-and-custom-templates-for-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Mural actions that support pagination

- [List Default and Custom Templates for Workspace](actions/list-default-and-custom-templates-for-workspace.md)
- [List Folders for Room](actions/list-folders-for-room.md)
- [List Murals for Room](actions/list-murals-for-room.md)
- [List Murals for Workspace](actions/list-murals-for-workspace.md)
- [List Open Rooms for Workspace](actions/list-open-rooms-for-workspace.md)
- [List Recent Templates for Workspace](actions/list-recent-templates-for-workspace.md)
- [List Recently Opened Murals for Workspace](actions/list-recently-opened-murals-for-workspace.md)
- [List Rooms for Workspace](actions/list-rooms-for-workspace.md)
- [List Workspaces](actions/list-workspaces.md)
