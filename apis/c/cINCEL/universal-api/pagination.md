# CINCEL Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model CINCEL expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/list-document-invites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "team": "string",
    "folder": "string",
    "document": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## CINCEL actions that support pagination

- [List Document Invites](actions/list-document-invites.md)
- [List Folders](actions/list-folders.md)
- [List Team Users](actions/list-team-users.md)
- [List User Documents](actions/list-user-documents.md)
- [List User Teams](actions/list-user-teams.md)
- [List Users](actions/list-users.md)
