# Sumtracker Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Sumtracker expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumtracker/actions/list-bundle-components/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Sumtracker actions that support pagination

- [List Bundle Components](actions/list-bundle-components.md)
- [List Goods Receipt Note Lines](actions/list-grn-lines.md)
- [List Goods Receipt Notes](actions/list-grns.md)
- [List Purchase Orders or Stock Transfers](actions/list-orders.md)
- [List Purchase Order Lines](actions/list-po-lines.md)
- [List Products](actions/list-products.md)
- [List Stock Adjustment Document Lines](actions/list-stock-adjustment-document-lines.md)
- [List Stock Adjustment Documents](actions/list-stock-adjustment-documents.md)
- [List Stock Levels](actions/list-stock-levels.md)
- [List Suppliers](actions/list-suppliers.md)
