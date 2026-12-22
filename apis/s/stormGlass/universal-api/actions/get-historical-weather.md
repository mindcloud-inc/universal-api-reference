# Storm Glass: Get Historical Weather

Retrieves historical weather data from Storm Glass.

```
POST https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-historical-weather/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Storm Glass `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-historical-weather/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lat": "37.7749",
    "lng": "-122.4194",
    "params": "airTemperature,windSpeed,waveHeight",
    "start": "2026-04-15T00:00:00Z",
    "end": "2026-04-15T03:00:00Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-historical-weather/run', {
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
      "params": "airTemperature,windSpeed,waveHeight",
      "start": "2026-04-15T00:00:00Z",
      "end": "2026-04-15T03:00:00Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lat` | number | yes | Latitude of the desired coordinate in decimal degrees. Default: `37.7749`. |
| `lng` | number | yes | Longitude of the desired coordinate in decimal degrees. Default: `-122.4194`. |
| `params` | string | yes | Comma-separated historical weather parameters to retrieve, such as airTemperature,windSpeed,waveHeight. Default: `airTemperature,windSpeed,waveHeight`. |
| `start` | string | yes | UTC first hour as UNIX time or ISO time. Historical requests require a start and end window. Default: `2026-04-15T00:00:00Z`. |
| `end` | string | yes | UTC final hour as UNIX time or ISO time. Each historical response covers up to 10 days. Default: `2026-04-15T03:00:00Z`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `source` | string | no | Optional source such as sg, ecmwf, ecmwf:era5, cmems, or cmems:gopaf. Default: `sg`. |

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
| `hours` | array<object> | Hourly historical weather records for the requested coordinate and time window. |
| `meta` | object | Request metadata and quota details. |

## Native endpoint

Through the native Storm Glass API, this operation is `GET /historical/point` (base URL `https://api.stormglass.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-historical-weather.md) for the provider-specific parameters and requirements.

