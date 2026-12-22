# Pachca Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Pachca expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pachca/actions/list-chat-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## Pachca actions that support pagination

- [List chat members](actions/list-chat-members.md)
- [List chats](actions/list-chats.md)
- [List custom properties](actions/list-custom-properties.md)
- [List group tag users](actions/list-group-tag-users.md)
- [List group tags](actions/list-group-tags.md)
- [List messages](actions/list-messages.md)
- [List tasks](actions/list-tasks.md)
- [List users](actions/list-users.md)
- [Search chats](actions/search-chats.md)
- [Search messages](actions/search-messages.md)
- [Search users](actions/search-users.md)
