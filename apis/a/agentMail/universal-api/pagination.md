# Agent Mail Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Agent Mail expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentMail/actions/list-drafts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Agent Mail actions that support pagination

- [List Drafts](actions/list-drafts.md)
- [List Inbox Drafts](actions/list-inbox-drafts.md)
- [List Inbox List Entries](actions/list-inbox-list-entries.md)
- [List Inbox Messages](actions/list-inbox-messages.md)
- [List Inbox Threads](actions/list-inbox-threads.md)
- [List Inboxes](actions/list-inboxes.md)
- [List Threads](actions/list-threads.md)
- [List Webhooks](actions/list-webhooks.md)
