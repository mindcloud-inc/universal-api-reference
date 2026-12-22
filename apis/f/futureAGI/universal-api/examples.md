# FutureAGI Universal API Examples

These examples use the MindCloud API key and FutureAGI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Agent Definitions



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/futureAGI/actions/list-agent-definitions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/futureAGI/actions/list-agent-definitions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "currentPage": 1,
      "next": "string",
      "previous": "string",
      "results": [
        {}
      ],
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

See the full [List Agent Definitions action reference](actions/list-agent-definitions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/futureAGI/latest/actions/list-agent-definitions).
