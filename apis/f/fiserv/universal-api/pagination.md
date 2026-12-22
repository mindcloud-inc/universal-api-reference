# Fiserv Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Fiserv expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiserv/actions/list-checkout-sessions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "xAccountId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Fiserv actions that support pagination

- [List Checkout Sessions](actions/list-checkout-sessions.md)
- [List Payment Intents](actions/list-payment-intents.md)
- [List Payment Method Intents](actions/list-payment-method-intents.md)
- [List Payments For Payment Intent](actions/list-payments-for-payment-intent.md)
