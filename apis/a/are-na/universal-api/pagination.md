# Are.na Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Are.na expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/are-na/actions/list-block-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Are.na actions that support pagination

- [List Block Comments](actions/list-block-comments.md)
- [List Block Connections](actions/list-block-connections.md)
- [List Channel Connections](actions/list-channel-connections.md)
- [List Channel Contents](actions/list-channel-contents.md)
- [List Channel Followers](actions/list-channel-followers.md)
- [List Group Contents](actions/list-group-contents.md)
- [List Group Followers](actions/list-group-followers.md)
- [List User Contents](actions/list-user-contents.md)
- [List User Followers](actions/list-user-followers.md)
- [List User Following](actions/list-user-following.md)
- [List User Groups](actions/list-user-groups.md)
- [Search Are.na](actions/search-arena.md)
