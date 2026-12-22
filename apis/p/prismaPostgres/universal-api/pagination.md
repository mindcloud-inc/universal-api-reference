# Prisma Postgres Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Prisma Postgres expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prismaPostgres/actions/list-connections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Prisma Postgres actions that support pagination

- [List Connections](actions/list-connections.md)
- [List Database Connections](actions/list-database-connections.md)
- [List Databases](actions/list-databases.md)
- [List Integrations](actions/list-integrations.md)
- [List Project Databases](actions/list-project-databases.md)
- [List Projects](actions/list-projects.md)
- [List Workspace Integrations](actions/list-workspace-integrations.md)
- [List Workspaces](actions/list-workspaces.md)
