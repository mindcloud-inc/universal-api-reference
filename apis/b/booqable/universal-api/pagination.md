# Booqable Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Booqable expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/booqable/actions/get-product-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "month": "4",
    "year": "2026",
    "productId": "6774b37c-a832-4868-8ae9-b9c90cb5c75e"
  },
  "limit": 25,
  "offset": 0
}'
```

## Booqable actions that support pagination

- [Get Product Availability](actions/get-product-availability.md)
- [List Customers](actions/list-customers.md)
- [List Items](actions/list-items.md)
- [List Orders](actions/list-orders.md)
- [List Products](actions/list-products.md)
- [List Stock Items](actions/list-stock-items.md)
- [Search Customers](actions/search-customers.md)
- [Search Items](actions/search-items.md)
- [Search Orders](actions/search-orders.md)
- [Search Products](actions/search-products.md)
