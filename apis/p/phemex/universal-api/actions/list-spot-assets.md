# Phemex: List Spot Assets



```
POST https://connect.mindcloud.co/v2/universal/apps/phemex/actions/list-spot-assets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Phemex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phemex/actions/list-spot-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phemex/actions/list-spot-assets/run', {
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
      "": [
        {
          "balanceEv": 1,
          "currency": "string",
          "lastUpdateTimeNs": 1,
          "lockedTradingBalanceEv": 1,
          "lockedWithdrawEv": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].balanceEv` | number |  |
| `[].currency` | string |  |
| `[].lastUpdateTimeNs` | number |  |
| `[].lockedTradingBalanceEv` | number |  |
| `[].lockedWithdrawEv` | number |  |

## Native endpoint

Through the native Phemex API, this operation is `GET /spot/wallets` (base URL `https://api.phemex.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-spot-assets.md) for the provider-specific parameters and requirements.

