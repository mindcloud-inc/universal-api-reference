# Frame.io v4 Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Frame.io v4 expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frameioV4/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Frame.io v4 actions that support pagination

- [List Accounts](actions/list-accounts.md)
- [List Comments](actions/list-comments.md)
- [List Files](actions/list-files.md)
- [List Folder Children](actions/list-folder-children.md)
- [List Folders](actions/list-folders.md)
- [List Projects](actions/list-projects.md)
- [List Shares](actions/list-shares.md)
- [List Version Stack Children](actions/list-version-stack-children.md)
- [List Version Stacks](actions/list-version-stacks.md)
- [List Workspaces](actions/list-workspaces.md)
