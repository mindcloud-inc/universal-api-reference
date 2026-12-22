# Damstra Forms Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Damstra Forms expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/damstraForms/actions/list-actions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Damstra Forms actions that support pagination

- [List Actions](actions/list-actions.md)
- [List Drawing Annotations](actions/list-drawing-annotations.md)
- [List Drawing Views](actions/list-drawing-views.md)
- [List Drawings](actions/list-drawings.md)
- [List Forms](actions/list-forms.md)
- [List Memos](actions/list-memos.md)
- [List Projects](actions/list-projects.md)
- [List Punch Lists](actions/list-punch-lists.md)
- [List Templates](actions/list-templates.md)
- [List Users](actions/list-users.md)
