# Insighto.ai Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Insighto.ai expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insightoai/actions/list-assistants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Insighto.ai actions that support pagination

- [List Assistants](actions/list-assistants.md)
- [List Contacts](actions/list-contacts.md)
- [List Conversations](actions/list-conversations.md)
- [Get List Of Conversations By Contact Id](actions/list-conversations-by-contact-id.md)
- [List Data Source Files For Data Source Id](actions/list-data-source-files-by-datasource-id.md)
- [List Data Sources](actions/list-data-sources.md)
- [List Intents](actions/list-intents.md)
- [List Widgets](actions/list-widgets.md)
