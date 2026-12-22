# TAAPI.IO: Get Accelerator Oscillator

Retrieves Accelerator Oscillator indicator data from TAAPI.IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/tAAPIIO/actions/get-accelerator-oscillator/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TAAPI.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tAAPIIO/actions/get-accelerator-oscillator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "exchange": "string",
    "symbol": "string",
    "interval": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tAAPIIO/actions/get-accelerator-oscillator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "exchange": "string",
      "symbol": "string",
      "interval": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `exchange` | string | yes | Exchange to source the indicator data from, such as binance. |
| `symbol` | string | yes | Trading pair symbol such as BTC/USDT. |
| `interval` | string | yes | Timeframe such as 1h or 1d. |
| `lengthSlow` | number | no | Optional slow length for the oscillator calculation. |
| `lengthFast` | number | no | Optional fast length for the oscillator calculation. |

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

Through the native TAAPI.IO API, this operation is `GET /accosc` (base URL `https://api.taapi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-accelerator-oscillator.md) for the provider-specific parameters and requirements.

