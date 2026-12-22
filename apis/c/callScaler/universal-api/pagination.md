# CallScaler Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model CallScaler expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callScaler/actions/list-call-flow-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## CallScaler actions that support pagination

- [List Call Flow Versions](actions/list-call-flow-versions.md)
- [List Call Flows](actions/list-call-flows.md)
- [List Calls](actions/list-calls.md)
- [List Number Group Members](actions/list-number-group-members.md)
- [List Number Groups](actions/list-number-groups.md)
- [List Number Pools](actions/list-number-pools.md)
- [List Numbers](actions/list-numbers.md)
