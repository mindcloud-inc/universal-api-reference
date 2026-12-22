# Shadify Universal API Examples

These examples use the MindCloud API key and Shadify connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Generate Addition Expression

Retrieves a random addition expression from Shadify.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-addition-expression/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-addition-expression/run', {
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
      "answer": 1,
      "expression": "string",
      "first": 1,
      "operation": "string",
      "second": 1
    }
  ],
  "meta": {}
}
```

See the full [Generate Addition Expression action reference](actions/generate-addition-expression.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/shadify/latest/actions/generate-addition-expression).
