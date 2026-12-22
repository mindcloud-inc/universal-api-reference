# OpenWeather: Get Climatic Forecast by City Name

Retrieves a 30-day climate forecast from OpenWeather by city name.

```
POST https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-climatic-forecast-by-city-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-climatic-forecast-by-city-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-climatic-forecast-by-city-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | City name, optionally including state code and country code separated by commas. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": {},
      "cnt": 1,
      "cod": "string",
      "list": [
        {}
      ],
      "message": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | object |  |
| `cnt` | number |  |
| `cod` | string |  |
| `list` | array<object> |  |
| `message` | number |  |

## Native endpoint

Through the native OpenWeather API, this operation is `GET /data/2.5/forecast/climate` (base URL `https://api.openweathermap.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-climatic-forecast-by-city-name.md) for the provider-specific parameters and requirements.

