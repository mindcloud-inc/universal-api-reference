# YouGile Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model YouGile expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youGile/actions/list-boards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## YouGile actions that support pagination

- [List boards](actions/list-boards.md)
- [List chat messages](actions/list-chat-messages.md)
- [List columns](actions/list-columns.md)
- [List group chats](actions/list-group-chats.md)
- [List projects](actions/list-projects.md)
- [List recent tasks](actions/list-recent-tasks.md)
- [List tasks](actions/list-tasks.md)
- [List users](actions/list-users.md)
