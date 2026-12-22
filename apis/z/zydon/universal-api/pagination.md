# Zydon Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Zydon expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zydon/actions/list-brands/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Zydon actions that support pagination

- [List Brands](actions/list-brands.md)
- [List Categories](actions/list-categories.md)
- [List Companies](actions/list-companies.md)
- [List Financials](actions/list-financials.md)
- [List Measure Units](actions/list-measure-units.md)
- [List Orders](actions/list-orders.md)
- [List Partners](actions/list-partners.md)
- [List Payment Methods](actions/list-payment-methods.md)
- [List Price Tables](actions/list-price-tables.md)
- [List Products](actions/list-products.md)
- [List Profiles](actions/list-profiles.md)
- [List Sales](actions/list-sales.md)
- [List Sellers](actions/list-sellers.md)
- [List Variations](actions/list-variations.md)
- [List Warehouses](actions/list-warehouses.md)
