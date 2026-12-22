# Forecast: Generate Traffic Forecast

Generates traffic forecasts in Forecast.

```
POST https://connect.mindcloud.co/v2/universal/apps/forecast/actions/generate-traffic-forecast/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Forecast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/forecast/actions/generate-traffic-forecast/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "traffic-series-1",
    "data": {},
    "periods": "6",
    "frequency": "D",
    "trafficSettings.currentCapacity": "2200",
    "trafficSettings.baselineTraffic": "1500",
    "data[].date": "2024-01-01",
    "data[].value": "1200"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/forecast/actions/generate-traffic-forecast/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "traffic-series-1",
      "data": {},
      "periods": "6",
      "frequency": "D",
      "trafficSettings.currentCapacity": "2200",
      "trafficSettings.baselineTraffic": "1500",
      "data[].date": "2024-01-01",
      "data[].value": "1200"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | Default: `traffic-series-1`. |
| `data` | list<object> | yes |  |
| `periods` | number | yes | Default: `6`. |
| `frequency` | string | yes | Default: `D`. |
| `trafficSettings.currentCapacity` | number | yes | Default: `2200`. |
| `trafficSettings.baselineTraffic` | number | yes | Default: `1500`. |
| `dataType` | string | no | Default: `traffic`. |
| `confidenceLevel` | number | no | Default: `0.95`. |
| `data[].date` | string | yes | Default: `2024-01-01`. |
| `data[].value` | number | yes | Default: `1200`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-05-07T12:00:00.000Z",
      "forecast": 1,
      "lower": 1,
      "period": 1,
      "upper": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | date | Forecasted date for the traffic period. |
| `forecast` | number | Predicted traffic value for the forecast period. |
| `lower` | number | Lower confidence bound for the traffic forecast. |
| `period` | number | Relative forecast period index. |
| `upper` | number | Upper confidence bound for the traffic forecast. |

## Native endpoint

Through the native Forecast API, this operation is `POST /traffic-forecasting` (base URL `https://forecastapi.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-traffic-forecast.md) for the provider-specific parameters and requirements.

