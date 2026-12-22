# Zoho Recruit Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Zoho Recruit expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/get-related-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "moduleApiName": "Ava Chen",
    "recordId": "string",
    "relatedModule": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Zoho Recruit actions that support pagination

- [Get Related Records](actions/get-related-records.md)
- [List Notes](actions/list-notes.md)
- [List Records](actions/list-records.md)
- [Search Records](actions/search-records.md)
