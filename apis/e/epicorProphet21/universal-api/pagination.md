# Epicor Prophet 21 Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Epicor Prophet 21 expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/list-addresses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Epicor Prophet 21 actions that support pagination

- [List Addresses](actions/list-addresses.md)
- [List Contacts](actions/list-contacts.md)
- [List Customers](actions/list-customers.md)
- [List Quotes](actions/list-quotes.md)
- [List Sales Orders](actions/list-sales-orders.md)
- [Query Data View](actions/query-data-view.md)
- [Query Manifest Collection](actions/query-manifest-collection.md)
- [Query OData Table](actions/query-odata-table.md)
- [Query OData View](actions/query-odata-view.md)
