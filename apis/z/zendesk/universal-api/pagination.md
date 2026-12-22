# Zendesk Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Zendesk expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zendesk/actions/execute-view/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "view_id": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## Zendesk actions that support pagination

- [Execute View](actions/execute-view.md)
- [List Group Memberships](actions/list-group-memberships.md)
- [List Groups](actions/list-groups.md)
- [List Organization Memberships](actions/list-organization-memberships.md)
- [List Organizations](actions/list-organizations.md)
- [List Ticket Audits](actions/list-ticket-audits.md)
- [List Ticket Comments](actions/list-ticket-comments.md)
- [List Ticket Fields](actions/list-ticket-fields.md)
- [List Ticket Forms](actions/list-ticket-forms.md)
- [List Tickets](actions/list-tickets.md)
- [List Users](actions/list-users.md)
- [List Views](actions/list-views.md)
- [Search](actions/search.md)
- [Search Users](actions/search-users.md)
