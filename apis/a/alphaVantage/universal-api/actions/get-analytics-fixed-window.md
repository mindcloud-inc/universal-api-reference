# Alpha Vantage: Get Analytics Fixed Window

Retrieves analytics fixed window data from Alpha Vantage.

```
POST https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-analytics-fixed-window/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alpha Vantage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-analytics-fixed-window/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "CALCULATIONS": "string",
    "INTERVAL": "string",
    "OHLC": "string",
    "RANGE": "string",
    "SYMBOLS": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-analytics-fixed-window/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "CALCULATIONS": "string",
      "INTERVAL": "string",
      "OHLC": "string",
      "RANGE": "string",
      "SYMBOLS": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `CALCULATIONS` | string | yes | Query parameter $key for ANALYTICS_FIXED_WINDOW. |
| `INTERVAL` | string | yes | Query parameter $key for ANALYTICS_FIXED_WINDOW. |
| `OHLC` | string | yes | Query parameter $key for ANALYTICS_FIXED_WINDOW. |
| `RANGE` | string | yes | Query parameter $key for ANALYTICS_FIXED_WINDOW. |
| `SYMBOLS` | string | yes | Query parameter $key for ANALYTICS_FIXED_WINDOW. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meta_data": {},
      "payload": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meta_data` | object |  |
| `payload` | object |  |

## Native endpoint

Through the native Alpha Vantage API, this operation is `GET /query` (base URL `https://www.alphavantage.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-analytics-fixed-window.md) for the provider-specific parameters and requirements.

