# Evenium Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Evenium expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evenium/actions/list-event-part-registrations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": 1,
    "eventPartId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## Evenium actions that support pagination

- [List Event Part Registrations](actions/list-event-part-registrations.md)
- [List Event Parts](actions/list-event-parts.md)
- [List Events](actions/list-events.md)
- [List Guests](actions/list-guests.md)
