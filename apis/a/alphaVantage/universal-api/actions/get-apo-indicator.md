# Alpha Vantage: Get APO Indicator

Retrieves APO indicator data from Alpha Vantage.

```
POST https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-apo-indicator/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alpha Vantage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-apo-indicator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fastperiod": "string",
    "interval": "string",
    "matype": "string",
    "series_type": "string",
    "symbol": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-apo-indicator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fastperiod": "string",
      "interval": "string",
      "matype": "string",
      "series_type": "string",
      "symbol": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fastperiod` | string | yes | Query parameter $key for APO. |
| `interval` | string | yes | Query parameter $key for APO. |
| `matype` | string | yes | Query parameter $key for APO. |
| `series_type` | string | yes | Query parameter $key for APO. |
| `symbol` | string | yes | Query parameter $key for APO. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Meta Data": {},
      "Technical Analysis: APO": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Meta Data` | object |  |
| `Technical Analysis: APO` | object |  |

## Native endpoint

Through the native Alpha Vantage API, this operation is `GET /query` (base URL `https://www.alphavantage.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-apo-indicator.md) for the provider-specific parameters and requirements.

