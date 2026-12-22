# Coda Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Coda expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coda/actions/list-columns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string",
    "tableIdOrName": "Ava Chen"
  },
  "limit": 25,
  "offset": 0
}'
```

## Coda actions that support pagination

- [List Columns](actions/list-columns.md)
- [List Controls](actions/list-controls.md)
- [List Docs](actions/list-docs.md)
- [List Formulas](actions/list-formulas.md)
- [List Pages](actions/list-pages.md)
- [List Rows](actions/list-rows.md)
- [List Tables](actions/list-tables.md)
