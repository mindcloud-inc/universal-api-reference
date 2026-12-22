# Zoho Assist Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Zoho Assist expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoAssist/actions/list-session-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "all",
    "fromDate": 1,
    "toDate": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## Zoho Assist actions that support pagination

- [List Session Reports](actions/list-session-reports.md)
- [List Unattended Computers](actions/list-unattended-computers.md)
