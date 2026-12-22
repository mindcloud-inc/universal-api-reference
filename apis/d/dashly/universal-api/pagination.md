# Dashly Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Dashly expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dashly/actions/get-conversation-parts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Dashly actions that support pagination

- [Get Conversation Parts](actions/get-conversation-parts.md)
- [List Active Users](actions/list-active-users.md)
- [List App Conversations](actions/list-app-conversations.md)
- [List User Conversations](actions/list-user-conversations.md)
- [List User Events](actions/list-user-events.md)
