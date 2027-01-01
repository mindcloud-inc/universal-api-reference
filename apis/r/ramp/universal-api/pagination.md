# Ramp Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Ramp expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ramp/actions/get-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transactionId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Ramp actions that support pagination

- [Get Transaction](actions/get-transaction.md)
- [List Bills](actions/list-bills.md)
- [List Purchase Orders](actions/list-purchase-orders.md)
- [List Receipts](actions/list-receipts.md)
- [List Transactions](actions/list-transactions.md)
