# OpenWeather: Get Current Weather by ZIP

Retrieves current weather from OpenWeather by ZIP code.

```
POST https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-current-weather-by-zip/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-current-weather-by-zip/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "zip": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-current-weather-by-zip/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "zip": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `zip` | string | yes | ZIP code with optional country code, for example 94040,us. |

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
| `base` | string |  |
| `clouds` | object |  |
| `cod` | number |  |
| `coord` | object |  |
| `dt` | number |  |
| `id` | number |  |
| `main` | object |  |
| `name` | string |  |
| `sys` | object |  |
| `timezone` | number |  |
| `visibility` | number |  |
| `weather` | array<object> |  |
| `wind` | object |  |

## Native endpoint

Through the native OpenWeather API, this operation is `GET /data/2.5/weather` (base URL `https://api.openweathermap.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-weather-by-zip.md) for the provider-specific parameters and requirements.

