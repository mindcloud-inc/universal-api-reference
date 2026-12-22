# Alpha Vantage: Get STOCHRSI Indicator

Retrieves STOCHRSI indicator data from Alpha Vantage.

```
POST https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-stochrsi-indicator/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alpha Vantage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-stochrsi-indicator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fastdmatype": "string",
    "fastkperiod": "string",
    "interval": "string",
    "series_type": "string",
    "symbol": "string",
    "time_period": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-stochrsi-indicator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fastdmatype": "string",
      "fastkperiod": "string",
      "interval": "string",
      "series_type": "string",
      "symbol": "string",
      "time_period": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fastdmatype` | string | yes | Query parameter $key for STOCHRSI. |
| `fastkperiod` | string | yes | Query parameter $key for STOCHRSI. |
| `interval` | string | yes | Query parameter $key for STOCHRSI. |
| `series_type` | string | yes | Query parameter $key for STOCHRSI. |
| `symbol` | string | yes | Query parameter $key for STOCHRSI. |
| `time_period` | string | yes | Query parameter $key for STOCHRSI. |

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

Through the native Alpha Vantage API, this operation is `GET /query` (base URL `https://www.alphavantage.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stochrsi-indicator.md) for the provider-specific parameters and requirements.

