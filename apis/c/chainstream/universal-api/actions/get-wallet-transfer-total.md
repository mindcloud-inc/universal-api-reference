# Chainstream: Get Wallet Transfer Total

Retrieves wallet transfer totals from Chainstream.

```
POST https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-wallet-transfer-total/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chainstream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-wallet-transfer-total/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chain": "string",
    "walletAddress": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-wallet-transfer-total/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chain": "string",
      "walletAddress": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chain` | string | yes | A chain name listed in supported networks. |
| `walletAddress` | string | yes | An address of a wallet. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tokenAddress` | string | no | An address of a token. |
| `fromTimestamp` | number | no | Filter transfers after this timestamp (Unix epoch seconds). |
| `toTimestamp` | number | no | Filter transfers before this timestamp (Unix epoch seconds). |
| `minTokenAmount` | string | no | Minimum token amount filter (inclusive). |
| `maxTokenAmount` | string | no | Maximum token amount filter (inclusive). |
| `minTokenAmountInUsd` | string | no | Minimum token amount in USD filter (inclusive). |
| `maxTokenAmountInUsd` | string | no | Maximum token amount in USD filter (inclusive). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `total` | number |  |

## Native endpoint

Through the native Chainstream API, this operation is `GET /v2/wallet/:chain/:walletAddress/transfer-total` (base URL `https://api.chainstream.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-wallet-transfer-total.md) for the provider-specific parameters and requirements.

