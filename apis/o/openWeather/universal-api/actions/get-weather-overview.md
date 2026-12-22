# OpenWeather: Get Weather Overview

Retrieves an OpenWeather AI weather overview by date.

```
POST https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-weather-overview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-weather-overview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lat": 1,
    "lon": 1,
    "date": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-weather-overview/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lat": 1,
      "lon": 1,
      "date": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lat` | number | yes | Latitude of the location. |
| `lon` | number | yes | Longitude of the location. |
| `date` | string | yes | Date in YYYY-MM-DD format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "string",
      "lat": 1,
      "lon": 1,
      "tz": "string",
      "weather_overview": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string |  |
| `lat` | number |  |
| `lon` | number |  |
| `tz` | string |  |
| `weather_overview` | string |  |

## Native endpoint

Through the native OpenWeather API, this operation is `GET /data/3.0/onecall/overview` (base URL `https://api.openweathermap.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-weather-overview.md) for the provider-specific parameters and requirements.

