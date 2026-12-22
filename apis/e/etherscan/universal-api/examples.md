# Etherscan Universal API Examples

These examples use the MindCloud API key and Etherscan connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## eth_blockNumber

Retrieves the latest block number from Etherscan.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/etherscan/actions/eth-block-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/etherscan/actions/eth-block-number/run', {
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
      "id": 1,
      "jsonrpc": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

See the full [eth_blockNumber action reference](actions/eth-block-number.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/etherscan/latest/actions/eth-block-number).
