# Torque: Get Enso Balances



```
POST https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-enso-balances/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Torque `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-enso-balances/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eoaAddress": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-enso-balances/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eoaAddress": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eoaAddress` | string | yes | Externally owned account wallet address. Torque's live endpoint currently requires eoaAddress for this route. |
| `chainId` | number | no | Blockchain chain ID. Defaults to Ethereum mainnet when Torque provides a default. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": "string",
      "chainId": 1,
      "decimals": 1,
      "logoUri": "string",
      "name": "Ava Chen",
      "price": 1,
      "symbol": "string",
      "token": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | string |  |
| `chainId` | number |  |
| `decimals` | number |  |
| `logoUri` | string |  |
| `name` | string |  |
| `price` | number |  |
| `symbol` | string |  |
| `token` | object |  |

## Native endpoint

Through the native Torque API, this operation is `GET /enso/balances` (base URL `https://app.torque.fi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-enso-balances.md) for the provider-specific parameters and requirements.

