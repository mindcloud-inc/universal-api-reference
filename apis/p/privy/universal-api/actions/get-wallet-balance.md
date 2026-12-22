# Privy: Get Wallet Balance

Retrieves a wallet balance from Privy.

```
POST https://connect.mindcloud.co/v2/universal/apps/privy/actions/get-wallet-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Privy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/privy/actions/get-wallet-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "walletId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/privy/actions/get-wallet-balance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "walletId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `walletId` | string | yes | Privy wallet ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `asset` | string | no | Optional asset filter for the balance request. |
| `chain` | string | no | Optional chain filter for the balance request. |
| `includeCurrency` | string | no | Optional fiat currency code to include valuation data. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balances": [
        {
          "asset": "string",
          "chain": "string",
          "display_values": {},
          "raw_value": "string",
          "raw_value_decimals": 1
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
| `balances[].asset` | string |  |
| `balances[].chain` | string |  |
| `balances[].display_values` | object |  |
| `balances[].raw_value` | string |  |
| `balances[].raw_value_decimals` | number |  |

## Native endpoint

Through the native Privy API, this operation is `GET /v1/wallets/{{walletId}}/balance` (base URL `https://api.privy.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-wallet-balance.md) for the provider-specific parameters and requirements.

