# EODHD: List Earnings Trends

Retrieves earnings trends for symbols from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-earnings-trends/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-earnings-trends/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "symbols": "AAPL.US,MSFT.US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-earnings-trends/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "symbols": "AAPL.US,MSFT.US"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `symbols` | string | yes | Comma-separated EODHD tickers for earnings trend lookup. Example: `AAPL.US,MSFT.US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "earningsEstimateAvg": 1,
      "earningsEstimateHigh": 1,
      "earningsEstimateLow": 1,
      "growth": 1,
      "period": "string",
      "revenueEstimateAvg": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Ticker code. |
| `date` | date | Trend date. |
| `earningsEstimateAvg` | number | Average earnings estimate. |
| `earningsEstimateHigh` | number | High earnings estimate. |
| `earningsEstimateLow` | number | Low earnings estimate. |
| `growth` | number | Growth value. |
| `period` | string | Earnings period. |
| `revenueEstimateAvg` | number | Average revenue estimate. |

## Native endpoint

Through the native EODHD API, this operation is `GET /calendar/trends` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-earnings-trends.md) for the provider-specific parameters and requirements.

