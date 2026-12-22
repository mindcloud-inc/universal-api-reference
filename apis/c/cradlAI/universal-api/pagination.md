# Cradl AI Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Cradl AI expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cradlAI/actions/list-agent-runs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Cradl AI actions that support pagination

- [List Agent Runs](actions/list-agent-runs.md)
- [List Agents](actions/list-agents.md)
- [List Documents](actions/list-documents.md)
- [List Functions](actions/list-functions.md)
- [List Hooks](actions/list-hooks.md)
