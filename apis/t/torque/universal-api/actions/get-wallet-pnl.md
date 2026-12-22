# Torque: Get Wallet PnL



```
POST https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-wallet-pnl/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Torque `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-wallet-pnl/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-wallet-pnl/run', {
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "total_bought_volume_usd": 1,
      "total_buys": 1,
      "total_count_of_trades": 1,
      "total_realized_profit_percentage": 1,
      "total_realized_profit_usd": 1,
      "total_sells": 1,
      "total_sold_volume_usd": 1,
      "total_trade_volume": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `total_bought_volume_usd` | number |  |
| `total_buys` | number |  |
| `total_count_of_trades` | number |  |
| `total_realized_profit_percentage` | number |  |
| `total_realized_profit_usd` | number |  |
| `total_sells` | number |  |
| `total_sold_volume_usd` | number |  |
| `total_trade_volume` | number |  |

## Native endpoint

Through the native Torque API, this operation is `GET /moralis/wallet-pnl` (base URL `https://app.torque.fi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-wallet-pnl.md) for the provider-specific parameters and requirements.

