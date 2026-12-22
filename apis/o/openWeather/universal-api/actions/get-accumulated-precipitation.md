# OpenWeather: Get Accumulated Precipitation

Retrieves accumulated precipitation data from OpenWeather.

```
POST https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-accumulated-precipitation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-accumulated-precipitation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lat": 1,
    "lon": 1,
    "start": 1,
    "end": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-accumulated-precipitation/run', {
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
      "start": 1,
      "end": 1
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
| `start` | number | yes | Unix timestamp for the start of accumulation. |
| `end` | number | yes | Unix timestamp for the end of accumulation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "date": 1,
      "precipitation": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `date` | number |  |
| `precipitation` | number |  |

## Native endpoint

Through the native OpenWeather API, this operation is `GET https://history.openweathermap.org/data/2.5/history/accumulated_precipitation` (base URL `https://api.openweathermap.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-accumulated-precipitation.md) for the provider-specific parameters and requirements.

