# Zoho Desk Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Zoho Desk expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-layouts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "module": "tickets",
    "status": "all"
  },
  "limit": 25,
  "offset": 0
}'
```

## Zoho Desk actions that support pagination

- [List Layouts](actions/list-layouts.md)
- [List Tags on a Ticket](actions/list-tags-on-a-ticket.md)
- [List Tickets](actions/list-tickets.md)
- [Search Accounts](actions/search-accounts.md)
- [Search Contacts](actions/search-contacts.md)
- [Search Tags](actions/search-tags.md)
- [List Ticket Tags](actions/search-tags-copy.md)
- [Search Tickets](actions/search-tickets.md)
