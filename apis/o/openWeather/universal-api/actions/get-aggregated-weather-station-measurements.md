# OpenWeather: Get Aggregated Weather Station Measurements

Retrieves aggregated weather station measurements from OpenWeather.

```
POST https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-aggregated-weather-station-measurements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-aggregated-weather-station-measurements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stationIds": "string",
    "type": "string",
    "from": 1,
    "to": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-aggregated-weather-station-measurements/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stationIds": "string",
      "type": "string",
      "from": 1,
      "to": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stationIds` | string | yes | One or more station identifiers to filter measurements for. |
| `type` | string | yes | Aggregation type: hour, day, or month depending on provider support. |
| `from` | number | yes | Unix timestamp for the start of the aggregation window. |
| `to` | number | yes | Unix timestamp for the end of the aggregation window. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": 1,
      "humidity": 1,
      "pressure": 1,
      "station_id": "string",
      "temp": 1,
      "type": "string",
      "wind": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | number |  |
| `humidity` | number |  |
| `pressure` | number |  |
| `station_id` | string |  |
| `temp` | number |  |
| `type` | string |  |
| `wind` | number |  |

## Native endpoint

Through the native OpenWeather API, this operation is `GET /data/3.0/measurements` (base URL `https://api.openweathermap.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-aggregated-weather-station-measurements.md) for the provider-specific parameters and requirements.

