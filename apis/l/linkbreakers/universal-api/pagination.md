# Linkbreakers Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Linkbreakers expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkbreakers/actions/list-directories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Linkbreakers actions that support pagination

- [List Directories](actions/list-directories.md)
- [List Events](actions/list-events.md)
- [List Links](actions/list-links.md)
- [List Media Files](actions/list-media-files.md)
- [List Visitors](actions/list-visitors.md)
- [List Workflow Steps for a Link](actions/list-workflow-steps-for-a-link.md)
