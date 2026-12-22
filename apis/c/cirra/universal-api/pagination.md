# Cirra Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Cirra expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cirra/actions/get-user-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Cirra actions that support pagination

- [Get User Apps](actions/get-user-apps.md)
- [List Members](actions/list-members.md)
- [List Role App Permissions](actions/list-role-app-permissions.md)
- [List Role Model Permissions](actions/list-role-model-permissions.md)
- [List Roles](actions/list-roles.md)
- [List Threads](actions/list-threads.md)
