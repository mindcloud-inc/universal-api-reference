# Bigin by Zoho CRM Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Bigin by Zoho CRM expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/biginByZohoCRM/actions/list-deleted-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "moduleApiName": "Accounts"
  },
  "limit": 25,
  "offset": 0
}'
```

## Bigin by Zoho CRM actions that support pagination

- [List Deleted Records](actions/list-deleted-records.md)
- [List Notes](actions/list-notes.md)
- [List Record Attachments](actions/list-record-attachments.md)
- [List Record Notes](actions/list-record-notes.md)
- [List Records](actions/list-records.md)
- [List Related Records](actions/list-related-records.md)
- [List Users](actions/list-users.md)
