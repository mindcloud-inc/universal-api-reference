# Chainstream: Get Wallet PnL

Retrieves wallet PnL from Chainstream.

```
POST https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-wallet-pnl/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chainstream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-wallet-pnl/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-wallet-pnl/run', {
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
| `resolution` | string | no | PnL time resolution (1d, 7d, 30d, or all). Default: `1d`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avgProfitPerTradeInUsd": "string",
      "buyAmountInUsd": "string",
      "buys": "string",
      "losses": "string",
      "realizedProfitInUsd": "string",
      "resolution": "string",
      "sellAmountInUsd": "string",
      "sells": "string",
      "tokens": "string",
      "totalProfitInUsd": "string",
      "totalProfitRatio": "string",
      "totalTrades": "string",
      "unrealizedProfitInUsd": "string",
      "updatedAt": "string",
      "walletAddress": "string",
      "winRate": "string",
      "wins": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avgProfitPerTradeInUsd` | string |  |
| `buyAmountInUsd` | string |  |
| `buys` | string |  |
| `losses` | string |  |
| `realizedProfitInUsd` | string |  |
| `resolution` | string |  |
| `sellAmountInUsd` | string |  |
| `sells` | string |  |
| `tokens` | string |  |
| `totalProfitInUsd` | string |  |
| `totalProfitRatio` | string |  |
| `totalTrades` | string |  |
| `unrealizedProfitInUsd` | string |  |
| `updatedAt` | string |  |
| `walletAddress` | string |  |
| `winRate` | string |  |
| `wins` | string |  |

## Native endpoint

Through the native Chainstream API, this operation is `GET /v2/wallet/:chain/:walletAddress/pnl` (base URL `https://api.chainstream.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-wallet-pnl.md) for the provider-specific parameters and requirements.

