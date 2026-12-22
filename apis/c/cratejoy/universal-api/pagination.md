# Cratejoy Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Cratejoy expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cratejoy/actions/list-customer-addresses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## Cratejoy actions that support pagination

- [List Customer Addresses](actions/list-customer-addresses.md)
- [List Customers](actions/list-customers.md)
- [List Inventory Levels](actions/list-inventory-levels.md)
- [List Orders](actions/list-orders.md)
- [List Products](actions/list-products.md)
- [List Shipments](actions/list-shipments.md)
- [List Subscriptions](actions/list-subscriptions.md)
- [List Transactions](actions/list-transactions.md)
