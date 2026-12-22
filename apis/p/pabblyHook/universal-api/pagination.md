# Pabbly Hook Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Pabbly Hook expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblyHook/actions/filter-connections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "folderId": "67592783069f7717b89ba992"
  },
  "limit": 25,
  "offset": 0
}'
```

## Pabbly Hook actions that support pagination

- [Filter Connections](actions/filter-connections.md)
- [Filter Requests](actions/filter-requests.md)
- [Retrieve All Events](actions/retrieve-all-events.md)
- [Retrieve All Requests](actions/retrieve-all-requests.md)
