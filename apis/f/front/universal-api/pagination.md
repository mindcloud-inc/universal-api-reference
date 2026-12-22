# Front Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Front expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/front/actions/list-assigned-conversations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teammateId": "tea_123"
  },
  "limit": 25,
  "offset": 0
}'
```

## Front actions that support pagination

- [List Assigned Conversations](actions/list-assigned-conversations.md)
- [List Contact Conversations](actions/list-contact-conversations.md)
- [List Contacts](actions/list-contacts.md)
- [List Conversation Drafts](actions/list-conversation-drafts.md)
- [List Conversation Messages](actions/list-conversation-messages.md)
- [List Conversations](actions/list-conversations.md)
- [List Tags](actions/list-tags.md)
- [List Views](actions/list-views.md)
- [Search Conversations](actions/search-conversations.md)
