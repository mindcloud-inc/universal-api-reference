# Tumblr Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Tumblr expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tumblr/actions/get-published-blog-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "blogIdentifier": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Tumblr actions that support pagination

- [Get Published Blog Posts](actions/get-published-blog-posts.md)
- [Get User Dashboard](actions/get-user-dashboard.md)
- [List Blog Blocks](actions/list-blog-blocks.md)
- [List Blog Followers](actions/list-blog-followers.md)
- [List Blog Following](actions/list-blog-following.md)
- [List Blog Likes](actions/list-blog-likes.md)
- [List Queued Posts](actions/list-queued-posts.md)
- [List User Following](actions/list-user-following.md)
- [List User Likes](actions/list-user-likes.md)
