# condoo Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model condoo expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/condoo/actions/list-account-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## condoo actions that support pagination

- [List Account Logs](actions/list-account-logs.md)
- [List Account Payments](actions/list-account-payments.md)
- [List Custom Domains](actions/list-custom-domains.md)
- [List Goal Conversions](actions/list-goal-conversions.md)
- [List Goals](actions/list-goals.md)
- [List Pageviews](actions/list-pageviews.md)
- [List Visitors](actions/list-visitors.md)
- [List Websites](actions/list-websites.md)
