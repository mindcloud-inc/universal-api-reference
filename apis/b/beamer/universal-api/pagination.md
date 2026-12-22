# Beamer Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Beamer expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beamer/actions/list-post-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "postId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## Beamer actions that support pagination

- [List Post Comments](actions/list-post-comments.md)
- [List Post Reactions](actions/list-post-reactions.md)
- [List Posts](actions/list-posts.md)
- [List Unread Posts](actions/list-unread-posts.md)
