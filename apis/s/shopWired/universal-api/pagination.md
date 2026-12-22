# ShopWired Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model ShopWired expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopWired/actions/list-brands/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## ShopWired actions that support pagination

- [List active brands](actions/list-brands.md)
- [List categories](actions/list-categories.md)
- [List customers](actions/list-customers.md)
- [List filter groups](actions/list-filter-groups.md)
- [List incomplete orders](actions/list-incomplete-orders.md)
- [List newsletter subscribers](actions/list-newsletter-subscribers.md)
- [List order statuses](actions/list-order-statuses.md)
- [List orders](actions/list-orders.md)
- [List product reviews](actions/list-product-reviews.md)
- [List products](actions/list-products.md)
- [Search for orders](actions/search-orders.md)
- [Search products](actions/search-products.md)
