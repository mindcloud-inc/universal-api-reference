# Monday Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Monday expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monday/actions/get-board-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "boardsId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## Monday actions that support pagination

- [Get Board By Id](actions/get-board-by-id.md)
- [Get Board Items](actions/get-board-items.md)
- [Get Board Items by Column Value](actions/get-board-items-by-column-value.md)
- [Get Board Items with Sub Items](actions/get-board-items-sub-items.md)
- [Get Boards](actions/get-boards.md)
- [Get Boards With items](actions/get-boards-with-items.md)
- [Get Boards With items (GraphQL)](actions/get-boards-with-items-graph-ql.md)
