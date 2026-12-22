# Postmark Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Postmark expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmark/actions/list-bounces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Postmark actions that support pagination

- [List Bounces](actions/list-bounces.md)
- [List Domains](actions/list-domains.md)
- [List Sender Signatures](actions/list-sender-signatures.md)
- [List Servers](actions/list-servers.md)
- [List Templates](actions/list-templates.md)
- [Search Outbound Messages](actions/search-outbound-messages.md)
