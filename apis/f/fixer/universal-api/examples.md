# Fixer Universal API Examples

These examples use the MindCloud API key and Fixer connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Supported Symbols

Retrieves supported currency symbols from Fixer.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fixer/actions/list-supported-symbols/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fixer/actions/list-supported-symbols/run', {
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
      "code": "string",
      "description": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Supported Symbols action reference](actions/list-supported-symbols.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fixer/latest/actions/list-supported-symbols).
