# Fivetran Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Fivetran expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fivetran/actions/list-connections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Fivetran actions that support pagination

- [List Connections](actions/list-connections.md)
- [List Connector Types](actions/list-connector-types.md)
- [List Destinations](actions/list-destinations.md)
- [List Group Connections](actions/list-group-connections.md)
- [List Group Users](actions/list-group-users.md)
- [List Groups](actions/list-groups.md)
- [List Transformation Projects](actions/list-transformation-projects.md)
- [List Transformations](actions/list-transformations.md)
- [List Webhooks](actions/list-webhooks.md)
