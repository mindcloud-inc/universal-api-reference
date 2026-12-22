# Poof: Fetch Gas Price

Retrieves current gas price data from Poof.

```
POST https://connect.mindcloud.co/v2/universal/apps/poof/actions/fetch-gas-price/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Poof `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/poof/actions/fetch-gas-price/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "crypto": "usdc"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/poof/actions/fetch-gas-price/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "crypto": "usdc"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `crypto` | string | yes | Crypto asset code. Default: `usdc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "gasFeeCurrency": "string",
      "gasFeeInUsd": "string",
      "gasFeeUsdc": "string",
      "gasPriceEth": "string",
      "gasUsed": "string",
      "transactionFee": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `gasFeeCurrency` | string |  |
| `gasFeeInUsd` | string |  |
| `gasFeeUsdc` | string |  |
| `gasPriceEth` | string |  |
| `gasUsed` | string |  |
| `transactionFee` | string |  |

## Native endpoint

Through the native Poof API, this operation is `POST /gas_price` (base URL `https://www.poof.io/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-gas-price.md) for the provider-specific parameters and requirements.

