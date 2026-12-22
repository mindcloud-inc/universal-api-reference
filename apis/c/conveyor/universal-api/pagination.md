# Conveyor Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Conveyor expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/conveyor/actions/list-connections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Conveyor actions that support pagination

- [List Connections](actions/list-connections.md)
- [List Interactions](actions/list-interactions.md)
- [List Interactions By Connection](actions/list-interactions-by-connection.md)
- [List Interactions By Document](actions/list-interactions-by-document.md)
- [List Interactions By Question](actions/list-interactions-by-question.md)
- [List Knowledge Base Questions](actions/list-knowledge-base-questions.md)
