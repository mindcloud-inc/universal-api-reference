# Pexels Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Pexels expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pexels/actions/list-collection-media/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Pexels actions that support pagination

- [List Collection Media](actions/list-collection-media.md)
- [List Curated Photos](actions/list-curated-photos.md)
- [List Featured Collections](actions/list-featured-collections.md)
- [List My Collections](actions/list-my-collections.md)
- [List Popular Videos](actions/list-popular-videos.md)
- [Search Photos](actions/search-photos.md)
- [Search Videos](actions/search-videos.md)
