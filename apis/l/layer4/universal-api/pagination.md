# Layer4 Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Layer4 expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/layer4/actions/list-record-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bucketId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Layer4 actions that support pagination

- [List Record Requests](actions/list-record-requests.md)
- [List Records](actions/list-records.md)
- [List Token Requests](actions/list-token-requests.md)
- [List Tokens](actions/list-tokens.md)
- [List Wallets](actions/list-wallets.md)
