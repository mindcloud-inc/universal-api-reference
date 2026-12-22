# Instatus Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Instatus expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instatus/actions/list-components/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pageId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Instatus actions that support pagination

- [List Components](actions/list-components.md)
- [List Incidents](actions/list-incidents.md)
- [List Maintenances](actions/list-maintenances.md)
- [List Status Pages](actions/list-status-pages.md)
- [List Subscribers](actions/list-subscribers.md)
