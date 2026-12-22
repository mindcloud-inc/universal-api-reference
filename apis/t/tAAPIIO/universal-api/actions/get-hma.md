# TAAPI.IO: Get Hull Moving Average

Retrieves Hull Moving Average indicator data from TAAPI.IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/tAAPIIO/actions/get-hma/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TAAPI.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tAAPIIO/actions/get-hma/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "exchange": "binance",
    "symbol": "BTC/USDT",
    "interval": "1h",
    "period": "50"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tAAPIIO/actions/get-hma/run', {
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
      "interval": "1h",
      "period": "50",
      "period": "50"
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
| `period` | number | yes | Example: `50`. |
| `period` | number | yes | Example: `50`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | number |  |

## Native endpoint

Through the native TAAPI.IO API, this operation is `GET /hma` (base URL `https://api.taapi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-hma.md) for the provider-specific parameters and requirements.

