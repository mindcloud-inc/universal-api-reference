# Form.io Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Form.io expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formio/actions/list-admin-submissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Form.io actions that support pagination

- [List Admin Submissions](actions/list-admin-submissions.md)
- [List Form Submissions](actions/list-form-submissions.md)
- [List Forms](actions/list-forms-all.md)
- [List Resource Forms](actions/list-resource-forms.md)
- [List Roles](actions/list-roles.md)
- [List Standard Forms](actions/list-standard-forms.md)
- [List User Submissions](actions/list-user-submissions.md)
- [Search Forms](actions/search-forms.md)
- [Search Roles](actions/search-roles.md)
