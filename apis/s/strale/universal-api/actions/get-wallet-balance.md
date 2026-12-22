# Strale: Get Wallet Balance

Retrieves your wallet balance from Strale.

```
POST https://connect.mindcloud.co/v2/universal/apps/strale/actions/get-wallet-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Strale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/strale/actions/get-wallet-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/strale/actions/get-wallet-balance/run', {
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
      "balanceCents": 1,
      "currency": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balanceCents` | number | Wallet balance in cents. |
| `currency` | string | Wallet currency code. |

## Native endpoint

Through the native Strale API, this operation is `GET /v1/wallet/balance` (base URL `https://api.strale.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-wallet-balance.md) for the provider-specific parameters and requirements.

