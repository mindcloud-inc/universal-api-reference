# Mendix Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Mendix expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendix/actions/list-account-project-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "b8f3f8f9-245e-4c9e-b0a1-69d2e1f2aa10"
  },
  "limit": 25,
  "offset": 0
}'
```

## Mendix actions that support pagination

- [List Account Project Roles](actions/list-account-project-roles.md)
- [List Account Projects](actions/list-account-projects.md)
- [List Project Members](actions/list-project-members.md)
- [List Projects](actions/list-projects.md)
- [List User Projects](actions/list-user-projects.md)
