# Livestorm Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Livestorm expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/livestorm/actions/list-event-people/run" \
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

## Livestorm actions that support pagination

- [List Event People](actions/list-event-people.md)
- [List Event Sessions](actions/list-event-sessions.md)
- [List Events](actions/list-events.md)
- [List People](actions/list-people.md)
- [List People Attributes](actions/list-people-attributes.md)
- [List Session People](actions/list-session-people.md)
- [List Session Questions](actions/list-session-questions.md)
- [List Session Recordings](actions/list-session-recordings.md)
- [List Sessions](actions/list-sessions.md)
- [List Webhooks](actions/list-webhooks.md)
