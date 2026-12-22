# Refuge Restrooms Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Refuge Restrooms expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/refugeRestrooms/actions/list-restrooms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Refuge Restrooms actions that support pagination

- [List Restrooms](actions/list-restrooms.md)
- [Search Restrooms](actions/search-restrooms.md)
- [Search Restrooms by Date](actions/search-restrooms-by-date.md)
- [Search Restrooms by Location](actions/search-restrooms-by-location.md)
