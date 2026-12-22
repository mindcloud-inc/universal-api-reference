# Smartsheet Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Smartsheet expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/list-columns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sheetId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## Smartsheet actions that support pagination

- [List Columns](actions/list-columns.md)
- [List Sheet Attachments](actions/list-sheet-attachments.md)
- [List Sheets](actions/list-sheets.md)
- [List Workspaces](actions/list-workspaces.md)
