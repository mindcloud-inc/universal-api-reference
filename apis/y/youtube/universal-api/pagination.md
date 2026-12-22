# YouTube Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model YouTube expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youtube/actions/list-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "part": "snippet,contentDetails"
  },
  "limit": 25,
  "offset": 0
}'
```

## YouTube actions that support pagination

- [List Activities](actions/list-activities.md)
- [List Channels](actions/list-channels.md)
- [List Comment Threads](actions/list-comment-threads.md)
- [List Comments](actions/list-comments.md)
- [List Playlist Items](actions/list-playlist-items.md)
- [List Playlists](actions/list-playlists.md)
- [List Subscriptions](actions/list-subscriptions.md)
- [List Videos](actions/list-videos.md)
- [Search Videos](actions/search-videos.md)
