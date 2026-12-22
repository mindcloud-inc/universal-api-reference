# TAAPI.IO Universal API Examples

These examples use the MindCloud API key and TAAPI.IO connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get RSI

Retrieves RSI indicator data from TAAPI.IO.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tAAPIIO/actions/get-rsi/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tAAPIIO/actions/get-rsi/run', {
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

Example response:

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

See the full [Get RSI action reference](actions/get-rsi.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tAAPIIO/latest/actions/get-rsi).
