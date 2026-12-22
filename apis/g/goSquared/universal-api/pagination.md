# GoSquared Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model GoSquared expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/get-person-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "personId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## GoSquared actions that support pagination

- [Get Person Feed](actions/get-person-feed.md)
- [List Active Chats](actions/list-active-chats.md)
- [List Archived Chats](actions/list-archived-chats.md)
- [List Devices](actions/list-devices.md)
- [List Smart Group People](actions/list-smart-group-people.md)
- [List Tagged Visitors](actions/list-tagged-visitors.md)
- [Search People](actions/search-people.md)
