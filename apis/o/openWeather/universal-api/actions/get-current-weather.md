# OpenWeather: Get Current Weather

Retrieves current weather from OpenWeather by coordinates.

```
POST https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-current-weather/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-current-weather/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lat": 1,
    "lon": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-current-weather/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lat": 1,
      "lon": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lat` | number | yes | Latitude of the location to fetch weather for. |
| `lon` | number | yes | Longitude of the location to fetch weather for. |
| `units` | string | no | Units to use for temperature and wind speed. One of: `0`, `1`, `2`. |
| `lang` | string | no | Language code for weather condition descriptions. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "base": "string",
      "clouds": {},
      "cod": 1,
      "coord": {},
      "dt": 1,
      "id": 1,
      "main": {},
      "name": "Ava Chen",
      "sys": {},
      "timezone": 1,
      "visibility": 1,
      "weather": [
        {}
      ],
      "wind": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `base` | string | Internal parameter for the source of weather data. |
| `clouds` | object | Cloudiness information. |
| `cod` | number | Provider response code. |
| `coord` | object | Coordinates of the requested location. |
| `dt` | number | Time of data calculation as a Unix timestamp. |
| `id` | number | OpenWeather city identifier. |
| `main` | object | Main weather measurements such as temperature and pressure. |
| `name` | string | Resolved city name. |
| `sys` | object | System data about the location and station. |
| `timezone` | number | Shift in seconds from UTC. |
| `visibility` | number | Visibility in meters. |
| `weather` | array<object> | Weather conditions for the location. |
| `wind` | object | Wind measurements. |

## Native endpoint

Through the native OpenWeather API, this operation is `GET /data/2.5/weather` (base URL `https://api.openweathermap.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-weather.md) for the provider-specific parameters and requirements.

