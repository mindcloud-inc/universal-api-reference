# Botsonic Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Botsonic expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botsonic/actions/list-bot-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Botsonic actions that support pagination

- [List Bot Data](actions/list-bot-data.md)
- [List Bots](actions/list-bots.md)
- [List Conversations](actions/list-conversations.md)
- [List FAQs](actions/list-faqs.md)
- [List Starter Questions](actions/list-starter-questions.md)
