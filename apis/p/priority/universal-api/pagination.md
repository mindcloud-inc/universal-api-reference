# Priority Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Priority expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/priority/actions/list-ap-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Priority actions that support pagination

- [List AP Invoices](actions/list-ap-invoices.md)
- [List AR Invoices](actions/list-ar-invoices.md)
- [List Banks](actions/list-banks.md)
- [List Companies](actions/list-companies.md)
- [List Countries](actions/list-countries.md)
- [List Currencies](actions/list-currencies.md)
- [List Customer Documents](actions/list-customer-documents.md)
- [List Customers](actions/list-customers.md)
- [List Document Types](actions/list-document-types.md)
- [List Part Balances](actions/list-part-balances.md)
- [List Parts](actions/list-parts.md)
- [List Purchase Orders](actions/list-purchase-orders.md)
- [List Quotation Documents](actions/list-quotation-documents.md)
- [List Sales Orders](actions/list-sales-orders.md)
- [List Shippers](actions/list-shippers.md)
- [List Suppliers](actions/list-suppliers.md)
- [List Users](actions/list-users.md)
- [List Warehouses](actions/list-warehouses.md)
