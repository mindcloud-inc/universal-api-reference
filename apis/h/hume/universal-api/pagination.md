# Hume Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Hume expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hume/actions/list-chat-events/run" \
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

## Hume actions that support pagination

- [List chat events](actions/list-chat-events.md)
- [List chat group events](actions/list-chat-group-events.md)
- [List chat groups](actions/list-chat-groups.md)
- [List chats](actions/list-chats.md)
- [List config versions](actions/list-config-versions.md)
- [List configs](actions/list-configs.md)
- [List prompt versions](actions/list-prompt-versions.md)
- [List prompts](actions/list-prompts.md)
- [List tool versions](actions/list-tool-versions.md)
- [List tools](actions/list-tools.md)
- [List voices](actions/list-voices.md)
