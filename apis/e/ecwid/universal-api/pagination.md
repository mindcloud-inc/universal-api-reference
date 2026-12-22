# Ecwid Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Ecwid expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ecwid/actions/search-abandoned-carts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Ecwid actions that support pagination

- [Search Abandoned Carts](actions/search-abandoned-carts.md)
- [Search Categories](actions/search-categories.md)
- [Search Customers](actions/search-customers.md)
- [Search Discount Coupons](actions/search-discount-coupons.md)
- [Search Orders](actions/search-orders.md)
- [Search Product Brands](actions/search-product-brands.md)
- [Search Products](actions/search-products.md)
