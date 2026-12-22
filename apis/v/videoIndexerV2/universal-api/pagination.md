# Video Indexer (V2) Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Video Indexer (V2) expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/videoIndexerV2/actions/list-videos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "location": "string",
    "accountId": "string",
    "accessToken": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Video Indexer (V2) actions that support pagination

- [List Videos](actions/list-videos.md)
- [Search Videos](actions/search-videos.md)
