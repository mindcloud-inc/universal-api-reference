# Alpha Vantage: Get RSI Indicator

Retrieves RSI indicator data from Alpha Vantage.

```
POST https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-rsi-indicator/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alpha Vantage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-rsi-indicator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "series_type": "string",
    "time_period": "string",
    "symbol": "e.g. IBM",
    "interval": "0",
    "timePeriod": "e.g. 14",
    "seriesType": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-rsi-indicator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "series_type": "string",
      "time_period": "string",
      "symbol": "e.g. IBM",
      "interval": "0",
      "timePeriod": "e.g. 14",
      "seriesType": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `series_type` | string | yes | Query parameter $key for RSI. |
| `time_period` | string | yes | Query parameter $key for RSI. |
| `symbol` | string | yes | Query parameter $key for RSI. Example: `e.g. IBM`. |
| `interval` | string | yes | Query parameter $key for RSI. One of: `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`. |
| `timePeriod` | string | yes | Number of data points to evaluate. Example: `e.g. 14`. |
| `seriesType` | string | yes | Price series to use. One of: `0`, `1`, `2`, `3`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Information": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Information` | string |  |

## Native endpoint

Through the native Alpha Vantage API, this operation is `GET /query` (base URL `https://www.alphavantage.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-rsi-indicator.md) for the provider-specific parameters and requirements.

