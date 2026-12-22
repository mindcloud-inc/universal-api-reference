# Umbler Talk Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Umbler Talk expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/umblerTalk/actions/list-chats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Umbler Talk actions that support pagination

- [List Chats](actions/list-chats.md)
- [List Contact Chats](actions/list-contact-chats.md)
- [List Contacts](actions/list-contacts.md)
- [List Quick Answers](actions/list-quick-answers.md)
- [List Tags](actions/list-tags.md)
