# HelpSpace Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model HelpSpace expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpSpace/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## HelpSpace actions that support pagination

- [List Customers](actions/list-customers.md)
- [List Docs Articles](actions/list-docs-articles.md)
- [List Docs Categories](actions/list-docs-categories.md)
- [List Docs Sites](actions/list-docs-sites.md)
- [List Tags](actions/list-tags.md)
- [List Tasks](actions/list-tasks.md)
- [List Ticket Messages](actions/list-ticket-messages.md)
- [List Tickets](actions/list-tickets.md)
