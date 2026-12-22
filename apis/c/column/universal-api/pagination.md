# Column Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Column expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/column/actions/list-ach-transfers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Column actions that support pagination

- [List ACH Transfers](actions/list-ach-transfers.md)
- [List All Transfers](actions/list-all-transfers.md)
- [List Book Transfers](actions/list-book-transfers.md)
- [List Financial Institutions](actions/list-financial-institutions.md)
- [List Wire Transfers](actions/list-wire-transfers.md)
