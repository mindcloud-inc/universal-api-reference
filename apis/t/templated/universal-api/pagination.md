# Templated Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Templated expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/templated/actions/list-folder-templates/run" \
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

## Templated actions that support pagination

- [List Folder Templates](actions/list-folder-templates.md)
- [List Folders](actions/list-folders.md)
- [List Gallery Templates](actions/list-gallery-templates.md)
- [List Template Renders](actions/list-template-renders.md)
- [List Templates](actions/list-templates.md)
