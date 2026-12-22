# Webex Interact Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Webex Interact expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/filter-shortlinks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Webex Interact actions that support pagination

- [Filter shortlinks](actions/filter-shortlinks.md)
- [List contact lists](actions/list-contact-lists.md)
- [List contacts in list](actions/list-contacts-in-list.md)
- [List scheduled SMS by created date range](actions/list-scheduled-sms-by-created-date-range.md)
- [List scheduled SMS by scheduled date range](actions/list-scheduled-sms-by-scheduled-date-range.md)
- [List senders](actions/list-senders.md)
