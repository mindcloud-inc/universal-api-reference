# OpenWeather: Get One Call Daily Summary

Retrieves a One Call daily summary from OpenWeather.

```
POST https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-one-call-daily-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-one-call-daily-summary/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-one-call-daily-summary/run', {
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
      "cloud_cover": {},
      "date": "string",
      "humidity": {},
      "lat": 1,
      "lon": 1,
      "precipitation": {},
      "pressure": {},
      "temperature": {},
      "tz": "string",
      "units": "string",
      "wind": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cloud_cover` | object |  |
| `date` | string |  |
| `humidity` | object |  |
| `lat` | number |  |
| `lon` | number |  |
| `precipitation` | object |  |
| `pressure` | object |  |
| `temperature` | object |  |
| `tz` | string |  |
| `units` | string |  |
| `wind` | object |  |

## Native endpoint

Through the native OpenWeather API, this operation is `GET /data/3.0/onecall/day_summary` (base URL `https://api.openweathermap.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-one-call-daily-summary.md) for the provider-specific parameters and requirements.

