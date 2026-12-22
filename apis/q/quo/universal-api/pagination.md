# Quo Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Quo expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quo/actions/list-calls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "participants[]": [
      "string"
    ],
    "phoneNumberId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Quo actions that support pagination

- [List Calls](actions/list-calls.md)
- [List Contacts](actions/list-contacts.md)
- [List Conversations](actions/list-conversations.md)
- [List Messages](actions/list-messages.md)
- [List Users](actions/list-users.md)
