# Request Tracker (RT) Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Request Tracker (RT) expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/requestTrackerRT/actions/get-group-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Request Tracker (RT) actions that support pagination

- [Get Group Members](actions/get-group-members.md)
- [Get Ticket Attachments](actions/get-ticket-attachments.md)
- [Get Ticket History](actions/get-ticket-history.md)
- [Get User Groups](actions/get-user-groups.md)
- [List Queues](actions/list-queues.md)
- [Search Groups](actions/search-groups.md)
- [Search Queues](actions/search-queues.md)
- [Search Tickets](actions/search-tickets.md)
- [Search Users](actions/search-users.md)
