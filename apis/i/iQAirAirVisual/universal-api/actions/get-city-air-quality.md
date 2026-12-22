# IQAir AirVisual: Get City Air Quality



```
POST https://connect.mindcloud.co/v2/universal/apps/iQAirAirVisual/actions/get-city-air-quality/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IQAir AirVisual `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iQAirAirVisual/actions/get-city-air-quality/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "country": "USA",
    "state": "California",
    "city": "Los Angeles"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iQAirAirVisual/actions/get-city-air-quality/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "country": "USA",
      "state": "California",
      "city": "Los Angeles"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | yes | Country name exactly as returned by the List Countries action. Example: `USA`. |
| `state` | string | yes | State name exactly as returned by the List States action. Example: `California`. |
| `city` | string | yes | City name exactly as returned by the List Cities action. Example: `Los Angeles`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": "string",
      "country": "string",
      "current": {
        "pollution": {
          "aqicn": 1,
          "aqius": 1,
          "maincn": "string",
          "mainus": "string",
          "ts": "string"
        },
        "weather": {
          "heatIndex": 1,
          "hu": 1,
          "ic": "string",
          "pr": 1,
          "tp": 1,
          "ts": "string",
          "wd": 1,
          "ws": 1
        }
      },
      "location": {
        "coordinates": [
          1
        ],
        "type": "string"
      },
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string | City name for the requested air quality record. |
| `country` | string | Country name for the requested air quality record. |
| `current` | object | Current observation payload. |
| `current.pollution` | object | Current pollution measurements. |
| `current.pollution.aqicn` | number | China AQI value. |
| `current.pollution.aqius` | number | US AQI value. |
| `current.pollution.maincn` | string | Dominant China pollutant code. |
| `current.pollution.mainus` | string | Dominant US pollutant code. |
| `current.pollution.ts` | string | Timestamp for the pollution reading. |
| `current.weather` | object | Current weather measurements. |
| `current.weather.heatIndex` | number | Calculated heat index in Celsius. |
| `current.weather.hu` | number | Humidity percentage. |
| `current.weather.ic` | string | Weather icon code. |
| `current.weather.pr` | number | Atmospheric pressure in hPa. |
| `current.weather.tp` | number | Temperature in Celsius. |
| `current.weather.ts` | string | Timestamp for the weather reading. |
| `current.weather.wd` | number | Wind direction in degrees. |
| `current.weather.ws` | number | Wind speed in meters per second. |
| `location` | object | Geospatial location payload for the city. |
| `location.coordinates` | array<number> | Longitude and latitude coordinates in GeoJSON order. |
| `location.type` | string | GeoJSON geometry type. |
| `state` | string | State name for the requested air quality record. |

## Native endpoint

Through the native IQAir AirVisual API, this operation is `GET /v2/city` (base URL `https://api.airvisual.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-city-air-quality.md) for the provider-specific parameters and requirements.

