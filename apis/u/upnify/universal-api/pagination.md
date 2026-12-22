# Upnify Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Upnify expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upnify/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Upnify actions that support pagination

- [List Clients](actions/list-clients.md)
- [List Companies](actions/list-companies.md)
- [List Opportunities](actions/list-opportunities.md)
- [List Products](actions/list-products.md)
- [List Prospects](actions/list-prospects.md)
- [List Sales](actions/list-sales.md)
- [List Users](actions/list-users.md)
