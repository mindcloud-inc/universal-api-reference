# Solana Universal API Examples

These examples use the MindCloud API key and Solana connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Block Height

Retrieves the current block height from Solana.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/solana/actions/get-block-height/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/solana/actions/get-block-height/run', {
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
      "id": "string",
      "jsonrpc": "string",
      "result": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Block Height action reference](actions/get-block-height.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/solana/latest/actions/get-block-height).
