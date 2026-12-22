# TAAPI.IO: Get Candles

Retrieves candlestick data for a market from TAAPI.IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/tAAPIIO/actions/get-candles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TAAPI.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tAAPIIO/actions/get-candles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "exchange": "binance",
    "symbol": "BTC/USDT",
    "interval": "1h"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tAAPIIO/actions/get-candles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "exchange": "binance",
      "symbol": "BTC/USDT",
      "interval": "1h"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `exchange` | string | yes | Example: `binance`. |
| `symbol` | string | yes | Example: `BTC/USDT`. |
| `interval` | string | yes | Example: `1h`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "close": 1,
      "high": 1,
      "low": 1,
      "open": 1,
      "timestamp": 1,
      "timestampHuman": "string",
      "volume": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `close` | number |  |
| `high` | number |  |
| `low` | number |  |
| `open` | number |  |
| `timestamp` | number |  |
| `timestampHuman` | string |  |
| `volume` | number |  |

## Native endpoint

Through the native TAAPI.IO API, this operation is `GET /candles` (base URL `https://api.taapi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-candles.md) for the provider-specific parameters and requirements.

