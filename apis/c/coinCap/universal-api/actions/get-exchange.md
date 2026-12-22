# CoinCap: Get Exchange

Retrieves an exchange from CoinCap.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/get-exchange/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinCap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/get-exchange/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "exchange": "binance"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/get-exchange/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "exchange": "binance"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `exchange` | string | yes | The exchange ID to retrieve. Example: `binance`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "exchangeId": "string",
      "exchangeUrl": "https://example.com",
      "name": "Ava Chen",
      "percentTotalVolume": "string",
      "rank": "string",
      "socket": true,
      "tradingPairs": "string",
      "updated": 1,
      "volumeUsd": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `exchangeId` | string |  |
| `exchangeUrl` | string |  |
| `name` | string |  |
| `percentTotalVolume` | string |  |
| `rank` | string |  |
| `socket` | boolean |  |
| `tradingPairs` | string |  |
| `updated` | number |  |
| `volumeUsd` | string |  |

## Native endpoint

Through the native CoinCap API, this operation is `GET /exchanges/:exchange` (base URL `https://rest.coincap.io/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-exchange.md) for the provider-specific parameters and requirements.

