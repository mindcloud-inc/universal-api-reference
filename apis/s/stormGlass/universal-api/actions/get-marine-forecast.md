# Storm Glass: Get Marine Forecast

Retrieves marine weather forecasts from Storm Glass.

```
POST https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-marine-forecast/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Storm Glass `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-marine-forecast/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lat": "37.7749",
    "lng": "-122.4194",
    "params": "waveHeight,waveDirection,wavePeriod,swellHeight,swellDirection,swellPeriod,windWaveHeight,windWaveDirection,windWavePeriod,currentSpeed,currentDirection,waterTemperature,windSpeed"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-marine-forecast/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lat": "37.7749",
      "lng": "-122.4194",
      "params": "waveHeight,waveDirection,wavePeriod,swellHeight,swellDirection,swellPeriod,windWaveHeight,windWaveDirection,windWavePeriod,currentSpeed,currentDirection,waterTemperature,windSpeed"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lat` | number | yes | Latitude of the desired marine coordinate in decimal degrees. Default: `37.7749`. |
| `lng` | number | yes | Longitude of the desired marine coordinate in decimal degrees. Default: `-122.4194`. |
| `params` | string | yes | Comma-separated marine parameters to retrieve, such as waveHeight,swellHeight,windSpeed. Default: `waveHeight,waveDirection,wavePeriod,swellHeight,swellDirection,swellPeriod,windWaveHeight,windWaveDirection,windWavePeriod,currentSpeed,currentDirection,waterTemperature,windSpeed`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `source` | string | no | Optional single source or comma-separated sources. Use sg for Storm Glass AI. Default: `sg`. |
| `start` | string | no | Optional UTC start timestamp as UNIX time or URL-encoded ISO time. |
| `end` | string | no | Optional UTC end timestamp as UNIX time or URL-encoded ISO time. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hours": [
        {}
      ],
      "meta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hours` | array<object> | Hourly marine forecast records for the requested coordinate. |
| `meta` | object | Request metadata, quota, and location details. |

## Native endpoint

Through the native Storm Glass API, this operation is `GET /weather/point` (base URL `https://api.stormglass.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-marine-forecast.md) for the provider-specific parameters and requirements.

