# Sender Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Sender expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sender/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Sender actions that support pagination

- [List Campaigns](actions/list-campaigns.md)
- [List Fields](actions/list-fields.md)
- [List Groups](actions/list-groups.md)
- [List Segments](actions/list-segments.md)
- [List Subscribers](actions/list-subscribers.md)
- [List Subscribers in Group](actions/list-subscribers-in-group.md)
- [List Transactional Campaigns](actions/list-transactional-campaigns.md)
