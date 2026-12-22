# WhautoChat Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model WhautoChat expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whautoChat/actions/get-broadcast-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "broadcastId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## WhautoChat actions that support pagination

- [Get Broadcast Logs](actions/get-broadcast-logs.md)
- [List/Search Broadcasts](actions/list-search-broadcasts.md)
- [List/Search Contact Tags](actions/list-search-contact-tags.md)
- [List/Search Segments](actions/list-search-segments.md)
- [List/Search Staff](actions/list-search-staff.md)
- [List Webhooks](actions/list-webhooks.md)
- [List Workspaces](actions/list-workspaces.md)
- [Search Contacts](actions/search-contacts.md)
