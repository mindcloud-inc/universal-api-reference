# Chainstream: Get DEX Quote

Retrieves a DEX quote from Chainstream.

```
POST https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-dex-quote/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chainstream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-dex-quote/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chain": "string",
    "dex": "string",
    "amount": "string",
    "inputMint": "string",
    "outputMint": "string",
    "exactIn": true,
    "slippage": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-dex-quote/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chain": "string",
      "dex": "string",
      "amount": "string",
      "inputMint": "string",
      "outputMint": "string",
      "exactIn": true,
      "slippage": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chain` | string | yes | A chain name listed in supported networks |
| `dex` | string | yes | DEX identifier |
| `amount` | string | yes | Amount to quote |
| `inputMint` | string | yes | Input token mint address |
| `outputMint` | string | yes | Output token mint address |
| `exactIn` | boolean | yes | Whether the amount is exact input |
| `slippage` | number | yes | Slippage tolerance percentage |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amountOut": "string",
      "currentPrice": "string",
      "executionPrice": "string",
      "fee": "string",
      "minAmountOut": "string",
      "priceImpact": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountOut` | string |  |
| `currentPrice` | string |  |
| `executionPrice` | string |  |
| `fee` | string |  |
| `minAmountOut` | string |  |
| `priceImpact` | string |  |

## Native endpoint

Through the native Chainstream API, this operation is `GET /v2/dex/:chain/quote` (base URL `https://api.chainstream.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-dex-quote.md) for the provider-specific parameters and requirements.

