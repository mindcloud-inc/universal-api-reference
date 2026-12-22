# Mediastack Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Mediastack expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mediastack/actions/search-historical-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "2026-04-30 or 2026-04-01,2026-04-30"
  },
  "limit": 25,
  "offset": 0
}'
```

## Mediastack actions that support pagination

- [Search Historical News](actions/search-historical-news.md)
- [Search News](actions/search-news.md)
- [Search News Sources](actions/search-news-sources.md)
