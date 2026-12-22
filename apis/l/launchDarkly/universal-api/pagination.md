# LaunchDarkly Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model LaunchDarkly expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/evaluate-flags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "environmentKey": "string",
    "projectKey": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## LaunchDarkly actions that support pagination

- [Evaluate Flags](actions/evaluate-flags.md)
- [List Environments](actions/list-environments.md)
- [List Feature Flags](actions/list-feature-flags.md)
- [List Members](actions/list-members.md)
- [List Projects](actions/list-projects.md)
- [List Segments](actions/list-segments.md)
