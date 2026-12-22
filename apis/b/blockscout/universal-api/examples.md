# Blockscout Universal API Examples

These examples use the MindCloud API key and Blockscout connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Address Counters

Retrieves activity counters for an address from Blockscout.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blockscout/actions/get-address-counters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address_hash_param": "0xfFd12B32d000617551681973911Fd3ad49B89294"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blockscout/actions/get-address-counters/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address_hash_param": "0xfFd12B32d000617551681973911Fd3ad49B89294"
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
      "token_transfers_count": 1,
      "transactions_count": 1,
      "validations_count": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Address Counters action reference](actions/get-address-counters.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/blockscout/latest/actions/get-address-counters).
