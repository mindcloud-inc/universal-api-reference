# Shopify Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Shopify expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopify/actions/graphql-get-records-paginated/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Shopify actions that support pagination

- [GraphQL - Get Records (Paginated)](actions/graphql-get-records-paginated.md)
- [List All Orders](actions/list-all-orders-graphql.md)
- [List Companies](actions/list-companies-graphql.md)
- [List Customers](actions/list-customers-graphql.md)
- [List Deleted Product Events](actions/list-deleted-product-events.md)
- [List Locations](actions/list-locations.md)
- [List Orders](actions/list-orders.md)
- [List Product Variants](actions/list-product-variants.md)
- [List Products](actions/list-products.md)
