# Alpha Vantage: Get Analytics Sliding Window

Retrieves analytics sliding window data from Alpha Vantage.

```
POST https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-analytics-sliding-window/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alpha Vantage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-analytics-sliding-window/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "CALCULATIONS": "string",
    "INTERVAL": "string",
    "OHLC": "string",
    "RANGE": "string",
    "SYMBOLS": "string",
    "WINDOW_SIZE": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-analytics-sliding-window/run', {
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
      "SYMBOLS": "string",
      "WINDOW_SIZE": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `CALCULATIONS` | string | yes | Query parameter $key for ANALYTICS_SLIDING_WINDOW. |
| `INTERVAL` | string | yes | Query parameter $key for ANALYTICS_SLIDING_WINDOW. |
| `OHLC` | string | yes | Query parameter $key for ANALYTICS_SLIDING_WINDOW. |
| `RANGE` | string | yes | Query parameter $key for ANALYTICS_SLIDING_WINDOW. |
| `SYMBOLS` | string | yes | Query parameter $key for ANALYTICS_SLIDING_WINDOW. |
| `WINDOW_SIZE` | string | yes | Query parameter $key for ANALYTICS_SLIDING_WINDOW. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": "string",
      "trace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | string |  |
| `trace` | string |  |

## Native endpoint

Through the native Alpha Vantage API, this operation is `GET /query` (base URL `https://www.alphavantage.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-analytics-sliding-window.md) for the provider-specific parameters and requirements.

