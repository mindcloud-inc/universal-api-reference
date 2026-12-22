# Deskpro Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Deskpro expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/list-articles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Deskpro actions that support pagination

- [List Articles](actions/list-articles.md)
- [List Guides](actions/list-guides.md)
- [List Organization Tickets](actions/list-organization-tickets.md)
- [List Organizations](actions/list-organizations.md)
- [List People](actions/list-people.md)
- [List Person Tickets](actions/list-person-tickets.md)
- [List Ticket Approvals](actions/list-ticket-approvals.md)
- [List Ticket Filter Tickets](actions/list-ticket-filter-tickets.md)
- [List Ticket Filters](actions/list-ticket-filters.md)
- [List Ticket IDs](actions/list-ticket-ids.md)
- [List Ticket Logs](actions/list-ticket-logs.md)
- [List Ticket Messages](actions/list-ticket-messages.md)
- [List Tickets](actions/list-tickets.md)
