# Perigon Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Perigon expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/perigon/actions/get-story-counts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "splitBy": "DAY"
  },
  "limit": 25,
  "offset": 0
}'
```

## Perigon actions that support pagination

- [Get Story Counts](actions/get-story-counts.md)
- [Get Story History](actions/get-story-history.md)
- [Search Articles](actions/search-articles.md)
- [Search Companies](actions/search-companies.md)
- [Search Journalists](actions/search-journalists.md)
- [Search People](actions/search-people.md)
- [Search Sources](actions/search-sources.md)
- [Search Stories](actions/search-stories.md)
- [Search Summarizer](actions/search-summarizer.md)
- [Search Topics](actions/search-topics.md)
- [Search Wikipedia](actions/search-wikipedia.md)
