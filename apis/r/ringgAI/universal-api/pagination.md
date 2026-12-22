# Ringg AI Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Ringg AI expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/download-call-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Ringg AI actions that support pagination

- [Download Call History](actions/download-call-history.md)
- [Get All Campaigns](actions/get-all-campaigns.md)
- [Get Assistants](actions/get-assistants.md)
- [Get Call History](actions/get-call-history.md)
- [Get Workspace Numbers](actions/get-workspace-numbers.md)
- [List Workspace Users](actions/list-workspace-users.md)
