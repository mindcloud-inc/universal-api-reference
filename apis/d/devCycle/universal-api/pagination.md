# DevCycle Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model DevCycle expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/devCycle/actions/list-audiences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## DevCycle actions that support pagination

- [List Audiences](actions/list-audiences.md)
- [List Custom Properties](actions/list-custom-properties.md)
- [List Environments](actions/list-environments.md)
- [List Feature Audit Entries](actions/list-feature-audit-entries.md)
- [List Features](actions/list-features.md)
- [List Metrics](actions/list-metrics.md)
- [List Project Stale Features](actions/list-project-stale-features.md)
- [List Projects](actions/list-projects.md)
- [List Variables](actions/list-variables.md)
- [List Webhooks](actions/list-webhooks.md)
