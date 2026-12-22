# ProfitWell Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model ProfitWell expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/profitWell/actions/list-retain-unsubscribed-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "interventionType": "reactivation"
  },
  "limit": 25,
  "offset": 0
}'
```

## ProfitWell actions that support pagination

- [List Retain Unsubscribed Customers](actions/list-retain-unsubscribed-customers.md)
- [Search Customers](actions/search-customers.md)
