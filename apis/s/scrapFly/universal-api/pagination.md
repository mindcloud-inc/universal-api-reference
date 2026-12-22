# ScrapFly Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model ScrapFly expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapFly/actions/list-crawled-ur-ls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "crawlerUuid": "bf7282d8-818f-4a17-b3d7-a97a8f49ee65"
  },
  "limit": 25,
  "offset": 0
}'
```

## ScrapFly actions that support pagination

- [List Crawled URLs](actions/list-crawled-ur-ls.md)
