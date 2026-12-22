# folk Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model folk expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/folk/actions/list-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## folk actions that support pagination

- [List Companies](actions/list-companies.md)
- [List Group Custom Fields](actions/list-group-custom-fields.md)
- [List Groups](actions/list-groups.md)
- [List Notes](actions/list-notes.md)
- [List People](actions/list-people.md)
- [List Reminders](actions/list-reminders.md)
- [List Users](actions/list-users.md)
