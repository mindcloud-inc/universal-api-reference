# Jobber Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Jobber expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jobber/actions/execute-graphql/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Jobber actions that support pagination

- [Execute GraphQL](actions/execute-graphql.md)
- [List Clients](actions/list-clients.md)
- [List Invoices](actions/list-invoices.md)
- [List Items](actions/list-items.md)
- [List Jobs](actions/list-jobs.md)
- [List Payments](actions/list-payments.md)
- [List Quotes](actions/list-quotes.md)
