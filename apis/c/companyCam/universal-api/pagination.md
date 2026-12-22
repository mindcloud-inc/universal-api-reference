# CompanyCam Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model CompanyCam expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companyCam/actions/list-all-checklists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## CompanyCam actions that support pagination

- [List All Checklists](actions/list-all-checklists.md)
- [List Groups](actions/list-groups.md)
- [List Photo Comments](actions/list-photo-comments.md)
- [List Photo Tags](actions/list-photo-tags.md)
- [List Photos](actions/list-photos.md)
- [List Project Comments](actions/list-project-comments.md)
- [List Project Documents](actions/list-project-documents.md)
- [List Project Labels](actions/list-project-labels.md)
- [List Project Photos](actions/list-project-photos.md)
- [List Project Users](actions/list-project-users.md)
- [List Project Videos](actions/list-project-videos.md)
- [List Projects](actions/list-projects.md)
- [List Tags](actions/list-tags.md)
- [List Users](actions/list-users.md)
- [List Videos](actions/list-videos.md)
