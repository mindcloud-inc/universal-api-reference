# PixieBrix Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model PixieBrix expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/list-database-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databasePk": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## PixieBrix actions that support pagination

- [List Database Assets](actions/list-database-assets.md)
- [List Database Records](actions/list-database-records.md)
- [List Databases](actions/list-databases.md)
- [List Deployments](actions/list-deployments.md)
- [List Groups](actions/list-groups.md)
- [List Organization Memberships](actions/list-organization-memberships.md)
- [List Organizations](actions/list-organizations.md)
- [List Package Versions](actions/list-package-versions.md)
- [List Packages](actions/list-packages.md)
- [List Registry Bricks](actions/list-registry-bricks.md)
