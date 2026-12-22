# Rillion Prime Pay Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Rillion Prime Pay expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-payment-audit-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchReferenceId": "RillionPay2",
    "referenceType": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Rillion Prime Pay actions that support pagination

- [List Payment Audit Logs](actions/list-payment-audit-logs.md)
- [List Payment Suppliers](actions/list-payment-suppliers.md)
- [List Payments](actions/list-payments.md)
