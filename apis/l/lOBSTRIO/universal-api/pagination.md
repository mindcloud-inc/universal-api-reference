# LOBSTR.IO Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model LOBSTR.IO expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## LOBSTR.IO actions that support pagination

- [Get Results](actions/get-results.md)
- [List Accounts](actions/list-accounts.md)
- [List Crawlers](actions/list-crawlers.md)
- [List Runs](actions/list-runs.md)
- [List Squids](actions/list-squids.md)
- [List Tasks](actions/list-tasks.md)
