# Microsoft SharePoint Online Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Microsoft SharePoint Online expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftSharePointOnline/actions/list-drive-root-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "driveId": "driveId"
  },
  "limit": 25,
  "offset": 0
}'
```

## Microsoft SharePoint Online actions that support pagination

- [List Drive Root Items](actions/list-drive-root-items.md)
- [List Folder Items](actions/list-folder-items.md)
- [List List Items](actions/list-list-items.md)
- [List Site Drives](actions/list-site-drives.md)
- [List Site Lists](actions/list-site-lists.md)
- [List Subsites](actions/list-subsites.md)
- [Search Drive Items](actions/search-drive-items.md)
- [Search Sites](actions/search-sites.md)
