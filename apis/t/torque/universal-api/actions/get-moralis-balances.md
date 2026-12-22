# Torque: Get Moralis Balances



```
POST https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-moralis-balances/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Torque `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-moralis-balances/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-moralis-balances/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | yes | Wallet address to query. |
| `chain` | string | no |  |
| `limit` | number | no | Maximum number of records to return. |
| `excludeSpam` | boolean | no |  |
| `excludeUnverifiedContracts` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": "string",
      "balanceFormatted": "string",
      "chainId": "string",
      "decimals": 1,
      "logoUri": "string",
      "name": "Ava Chen",
      "nativeToken": true,
      "portfolioPercentage": 1,
      "price": 1,
      "symbol": "string",
      "token": "string",
      "usdValue": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | string |  |
| `balanceFormatted` | string |  |
| `chainId` | string |  |
| `decimals` | number |  |
| `logoUri` | string |  |
| `name` | string |  |
| `nativeToken` | boolean |  |
| `portfolioPercentage` | number |  |
| `price` | number |  |
| `symbol` | string |  |
| `token` | string |  |
| `usdValue` | number |  |

## Native endpoint

Through the native Torque API, this operation is `GET /moralis/balances` (base URL `https://app.torque.fi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-moralis-balances.md) for the provider-specific parameters and requirements.

