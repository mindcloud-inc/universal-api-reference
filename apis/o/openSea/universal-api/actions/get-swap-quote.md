# OpenSea: Get Swap Quote

Retrieves a swap quote from OpenSea.

```
POST https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-swap-quote/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenSea `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-swap-quote/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromChain": "string",
    "fromAddress": "string",
    "toChain": "string",
    "toAddress": "string",
    "quantity": "string",
    "address": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-swap-quote/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromChain": "string",
      "fromAddress": "string",
      "toChain": "string",
      "toAddress": "string",
      "quantity": "string",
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
| `fromChain` | string | yes | Chain of the token to swap from |
| `fromAddress` | string | yes | Contract address of the token to swap from |
| `toChain` | string | yes | Chain of the token to swap to |
| `toAddress` | string | yes | Contract address of the token to swap to |
| `quantity` | string | yes | Amount to swap in the smallest unit of the token (e.g. wei for ETH) |
| `address` | string | yes | Wallet address executing the swap |
| `slippage` | number | no | Slippage tolerance (0.0 to 0.5, default: 0.01) |
| `recipient` | string | no | Recipient address (defaults to sender address) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | object |  |

## Native endpoint

Through the native OpenSea API, this operation is `GET /api/v2/swap/quote` (base URL `https://api.opensea.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-swap-quote.md) for the provider-specific parameters and requirements.

