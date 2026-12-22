# URL.dev Universal API Examples

These examples use the MindCloud API key and URL.dev connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current Weather

Retrieves current weather for coordinates from URL.dev.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uRLdev/actions/get-current-weather/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "latitude": "37.7749",
    "longitude": "-122.4194"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uRLdev/actions/get-current-weather/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "latitude": "37.7749",
      "longitude": "-122.4194"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "current": {
        "apparentTemperature": 1,
        "cloudCover": 1,
        "interval": 1,
        "isDay": 1,
        "precipitation": 1,
        "pressureMsl": 1,
        "rain": 1,
        "relativeHumidity2m": 1,
        "showers": 1,
        "snowfall": 1,
        "surfacePressure": 1,
        "temperature2m": 1,
        "time": "string",
        "weatherCode": 1,
        "weatherDescription": "string",
        "windDirection10m": 1,
        "windGusts10m": 1,
        "windSpeed10m": 1
      },
      "currentUnits": {
        "apparentTemperature": "string",
        "cloudCover": "string",
        "interval": "string",
        "isDay": "string",
        "precipitation": "string",
        "pressureMsl": "string",
        "rain": "string",
        "relativeHumidity2m": "string",
        "showers": "string",
        "snowfall": "string",
        "surfacePressure": "string",
        "temperature2m": "string",
        "time": "string",
        "weatherCode": "string",
        "windDirection10m": "string",
        "windGusts10m": "string",
        "windSpeed10m": "string"
      },
      "elevation": 1,
      "generationtimeMs": 1,
      "latitude": 1,
      "longitude": 1,
      "timezone": "string",
      "timezoneAbbreviation": "string",
      "utcOffsetSeconds": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Current Weather action reference](actions/get-current-weather.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/uRLdev/latest/actions/get-current-weather).
