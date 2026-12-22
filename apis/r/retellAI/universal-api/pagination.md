# Retell AI Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Retell AI expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/retellAI/actions/list-chat/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Retell AI actions that support pagination

- [List Chat](actions/list-chat.md)
- [List Chat Agents](actions/list-chat-agents.md)
- [List Phone Numbers](actions/list-phone-numbers.md)
- [List Retell LLMs](actions/list-retell-llms.md)
- [List Voice Agents](actions/list-voice-agents.md)
