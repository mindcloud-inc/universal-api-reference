# Extensiv 3PL Warehouse Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Extensiv 3PL Warehouse expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/list-adjustments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Extensiv 3PL Warehouse actions that support pagination

- [List Adjustments](actions/list-adjustments.md)
- [List Customers](actions/list-customers.md)
- [List Facilities](actions/list-facilities.md)
- [List Inventory](actions/list-inventory.md)
- [List Items](actions/list-items.md)
- [List Order Items](actions/list-order-items.md)
- [List Orders](actions/list-orders.md)
- [List Purchase Orders](actions/list-purchase-orders.md)
- [List Receivers](actions/list-receivers.md)
- [List Returns](actions/list-returns.md)
- [List SKU Union Aliases](actions/list-sku-union-aliases.md)
- [List Stock Details](actions/list-stock-details.md)
- [List Stock Summaries](actions/list-stock-summaries.md)
