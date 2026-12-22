# Crowdin Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Crowdin expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crowdin/actions/get-project-progress/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## Crowdin actions that support pagination

- [Get Project Progress](actions/get-project-progress.md)
- [List Branches](actions/list-branches.md)
- [List Directories](actions/list-directories.md)
- [List File Revisions](actions/list-file-revisions.md)
- [List Files](actions/list-files.md)
- [List Project Builds](actions/list-project-builds.md)
- [List Project Tasks](actions/list-project-tasks.md)
- [List Projects](actions/list-projects.md)
- [List Supported Languages](actions/list-supported-languages.md)
