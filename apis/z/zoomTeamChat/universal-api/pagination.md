# Zoom Team Chat Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Zoom Team Chat expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zoomTeamChat/actions/list-accounts-public-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Zoom Team Chat actions that support pagination

- [List Account's Public Channels](actions/list-accounts-public-channels.md)
- [List Channel Activity Logs](actions/list-channel-activity-logs.md)
- [List Channel Administrators](actions/list-channel-administrators.md)
- [List Channel Members](actions/list-channel-members.md)
- [List Members Of A Mention Group](actions/list-members-of-a-mention-group.md)
- [List Reminders](actions/list-reminders.md)
- [List Shared Space Channels](actions/list-shared-space-channels.md)
- [List Shared Spaces](actions/list-shared-spaces.md)
- [List User's Channels](actions/list-user-channels.md)
- [List User's Chat Messages](actions/list-users-chat-messages.md)
- [List User's Chat Sessions](actions/list-users-chat-sessions.md)
- [List User's Contacts](actions/list-users-contacts.md)
- [Search Company Contacts](actions/search-company-contacts.md)
