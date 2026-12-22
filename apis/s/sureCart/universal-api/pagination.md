# SureCart Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model SureCart expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sureCart/actions/list-checkouts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## SureCart actions that support pagination

- [List Checkouts](actions/list-checkouts.md)
- [List Customers](actions/list-customers.md)
- [List Orders](actions/list-orders.md)
- [List Prices](actions/list-prices.md)
- [List Products](actions/list-products.md)
- [List Purchases](actions/list-purchases.md)
- [List Refunds](actions/list-refunds.md)
- [List Subscriptions](actions/list-subscriptions.md)
- [List Webhook Endpoints](actions/list-webhook-endpoints.md)
