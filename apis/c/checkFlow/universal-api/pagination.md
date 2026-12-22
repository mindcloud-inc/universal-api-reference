# CheckFlow Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model CheckFlow expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/checkFlow/actions/find-checklists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateKey": "0e7ad584-7788-4ab1-95a6-ca0a5b444cbb"
  },
  "limit": 25,
  "offset": 0
}'
```

## CheckFlow actions that support pagination

- [Find Checklists](actions/find-checklists.md)
- [Get Checklist Details](actions/get-checklist-details.md)
- [Get Uploaded Checklist Files](actions/get-uploaded-checklist-files.md)
- [List Tasks by Task Key](actions/list-tasks-by-task-key.md)
