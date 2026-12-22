# Fiddle Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Fiddle expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Fiddle actions that support pagination

- [List Customers](actions/list-customers.md)
- [List Inventory Items](actions/list-inventory-items.md)
- [List Inventory Locations](actions/list-inventory-locations.md)
- [List Inventory Lots](actions/list-inventory-lots.md)
- [List Purchase Orders](actions/list-purchase-orders.md)
- [List Quarantined Lots](actions/list-quarantined-lots.md)
- [List Sales Order Items](actions/list-sales-order-items.md)
- [List Sales Orders](actions/list-sales-orders.md)
- [List Suppliers](actions/list-suppliers.md)
- [List Work Orders](actions/list-work-orders.md)
