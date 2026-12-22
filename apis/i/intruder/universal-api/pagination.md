# Intruder Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Intruder expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intruder/actions/list-issue-occurrences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "issueId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Intruder actions that support pagination

- [List Issue Occurrences](actions/list-issue-occurrences.md)
- [List Issues](actions/list-issues.md)
- [List Scan Schedules](actions/list-scan-schedules.md)
- [List Scans](actions/list-scans.md)
- [List Target API Schemas](actions/list-target-api-schemas.md)
- [List Target Authentications](actions/list-target-authentications.md)
- [List Targets](actions/list-targets.md)
