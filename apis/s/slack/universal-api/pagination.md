# Slack Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Slack expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/slack/actions/get-file-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channel": "string",
    "file": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Slack actions that support pagination

- [Get File Information](actions/get-file-information.md)
- [List Channel Messages](actions/list-channel-messages.md)
- [List Channels](actions/list-channels.md)
- [List Files](actions/list-files.md)
- [List Items](actions/list-items.md)
- [List Scheduled Messages](actions/list-scheduled-messages.md)
- [List Users](actions/list-users.md)
- [Search Channels and Users](actions/search-channels-and-users.md)
