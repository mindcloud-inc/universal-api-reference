# Mempool Universal API Examples

These examples use the MindCloud API key and Mempool connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Address Summary

Retrieves summary details for an address from Mempool.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-address-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-address-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": "string"
    }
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
      "address": "string",
      "chain_stats": {},
      "mempool_stats": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Address Summary action reference](actions/get-address-summary.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mempool/latest/actions/get-address-summary).
