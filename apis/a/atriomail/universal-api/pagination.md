# Atriomail Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Atriomail expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atriomail/actions/list-catch-alls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Atriomail actions that support pagination

- [List Catch-Alls](actions/list-catch-alls.md)
- [List Domain Mailboxes](actions/list-domain-mailboxes.md)
- [List Domains](actions/list-domains.md)
- [List Forwarders](actions/list-forwarders.md)
- [List Mailboxes](actions/list-mailboxes.md)
- [List Migrations](actions/list-migrations.md)
- [List Users](actions/list-users.md)
