# 100Hires ATS Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model 100Hires ATS expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hiresATS/actions/list-applications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## 100Hires ATS actions that support pagination

- [List Applications](actions/list-applications.md)
- [List Candidates](actions/list-candidates.md)
- [List Jobs](actions/list-jobs.md)
- [List User Mail Accounts](actions/list-user-mail-accounts.md)
- [List Users](actions/list-users.md)
