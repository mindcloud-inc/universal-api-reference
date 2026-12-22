# Torque: Get Token Prices



```
POST https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-token-prices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Torque `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-token-prices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "symbols": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-token-prices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "symbols": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `symbols` | string | yes | Comma-separated token symbols. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fullyDilutedValuation": 1,
      "lastUpdated": "2026-05-07T12:00:00.000Z",
      "marketCap": 1,
      "price": 1,
      "priceChange24h": 1,
      "priceChange7d": 1,
      "source": "string",
      "symbol": "string",
      "totalVolume24h": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fullyDilutedValuation` | number |  |
| `lastUpdated` | date |  |
| `marketCap` | number |  |
| `price` | number |  |
| `priceChange24h` | number |  |
| `priceChange7d` | number |  |
| `source` | string |  |
| `symbol` | string |  |
| `totalVolume24h` | number |  |

## Native endpoint

Through the native Torque API, this operation is `GET /token-prices` (base URL `https://app.torque.fi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-token-prices.md) for the provider-specific parameters and requirements.

