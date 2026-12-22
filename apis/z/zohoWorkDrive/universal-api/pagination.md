# Zoho WorkDrive Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Zoho WorkDrive expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoWorkDrive/actions/get-files-in-my-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "myfolderId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Zoho WorkDrive actions that support pagination

- [Get Files in My Folders](actions/get-files-in-my-folders.md)
- [Get Files in Shared with Me](actions/get-files-in-shared-with-me.md)
- [Get Recent Files](actions/get-recent-files.md)
- [Get Team Folder Files and Folders](actions/get-team-folder-files-and-folders.md)
- [Get Team Folders in a Team](actions/get-team-folders-in-a-team.md)
- [List Files/Folders inside a Folder](actions/list-files-folders-inside-a-folder.md)
- [Search across Team](actions/search-across-team.md)
- [Search in My Folders](actions/search-in-my-folders.md)
