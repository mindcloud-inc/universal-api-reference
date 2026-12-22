# Billingo Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Billingo expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billingo/actions/list-bank-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Billingo actions that support pagination

- [List Bank Accounts](actions/list-bank-accounts.md)
- [List Document Blocks](actions/list-document-blocks.md)
- [List Documents](actions/list-documents.md)
- [List Partners](actions/list-partners.md)
- [List Products](actions/list-products.md)
- [List Spendings](actions/list-spendings.md)
