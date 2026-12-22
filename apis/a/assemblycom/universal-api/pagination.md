# Assembly.com Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Assembly.com expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assemblycom/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Assembly.com actions that support pagination

- [List Clients](actions/list-clients.md)
- [List Companies](actions/list-companies.md)
- [List Invoices](actions/list-invoices.md)
- [List Message Channels](actions/list-message-channels.md)
- [List Messages](actions/list-messages.md)
- [List Notes](actions/list-notes.md)
- [List Payments](actions/list-payments.md)
- [List Subscriptions](actions/list-subscriptions.md)
- [List Tasks](actions/list-tasks.md)
