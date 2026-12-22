# Permit.io Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Permit.io expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/permitio/actions/list-audit-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projId": "string",
    "envId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Permit.io actions that support pagination

- [List Audit Logs](actions/list-audit-logs.md)
- [List Environments](actions/list-environments.md)
- [List Organizations](actions/list-organizations.md)
- [List Projects](actions/list-projects.md)
- [List Resources](actions/list-resources.md)
- [List Role Assignments](actions/list-role-assignments.md)
- [List Roles](actions/list-roles.md)
- [List Tenants](actions/list-tenants.md)
- [List Users](actions/list-users.md)
