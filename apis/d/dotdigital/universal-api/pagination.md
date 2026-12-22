# Dotdigital Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Dotdigital expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dotdigital/actions/get-all-campaigns-with-filters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Dotdigital actions that support pagination

- [Get All Campaigns With Filters](actions/get-all-campaigns-with-filters.md)
- [Get Forms](actions/get-forms.md)
- [Get Lists](actions/get-lists.md)
- [Get Private Lists](actions/get-private-lists.md)
- [Get Programs](actions/get-programs.md)
- [Get Public Lists](actions/get-public-lists.md)
- [Get Templates](actions/get-templates.md)
