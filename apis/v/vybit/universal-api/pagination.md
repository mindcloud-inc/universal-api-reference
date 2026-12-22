# Vybit Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Vybit expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vybit/actions/list-all-peeps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Vybit actions that support pagination

- [List All Peeps](actions/list-all-peeps.md)
- [List Logs for Owned Vybit](actions/list-logs-for-owned-vybit.md)
- [List Logs for Subscription Following](actions/list-logs-for-subscription-following.md)
- [List Peeps for Vybit](actions/list-peeps-for-vybit.md)
