# RunSensible Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model RunSensible expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runSensible/actions/list-appointments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## RunSensible actions that support pagination

- [List Appointments](actions/list-appointments.md)
- [List Contacts](actions/list-contacts.md)
- [List Invoices](actions/list-invoices.md)
- [List Notes](actions/list-notes.md)
- [List Opportunities](actions/list-opportunities.md)
- [List Projects](actions/list-projects.md)
- [List Quotes](actions/list-quotes.md)
- [List Teams](actions/list-teams.md)
- [List Tickets](actions/list-tickets.md)
