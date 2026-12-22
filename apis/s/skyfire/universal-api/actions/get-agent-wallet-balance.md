# Skyfire: Get Agent Wallet Balance

Retrieves an agent wallet balance from Skyfire.

```
POST https://connect.mindcloud.co/v2/universal/apps/skyfire/actions/get-agent-wallet-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Skyfire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skyfire/actions/get-agent-wallet-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/skyfire/actions/get-agent-wallet-balance/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "available": "string",
      "heldAmount": "string",
      "pendingCharges": "string",
      "pendingDeposits": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | string |  |
| `heldAmount` | string |  |
| `pendingCharges` | string |  |
| `pendingDeposits` | string |  |

## Native endpoint

Through the native Skyfire API, this operation is `GET /agents/balance` (base URL `https://api.skyfire.xyz/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent-wallet-balance.md) for the provider-specific parameters and requirements.

