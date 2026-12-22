# OpenWeather: Get Solar Interval Data

Retrieves solar interval data from OpenWeather.

```
POST https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-solar-interval-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-solar-interval-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "locationId": "string",
    "date": "string",
    "interval": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-solar-interval-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "locationId": "string",
      "date": "string",
      "interval": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `locationId` | string | yes | Solar location identifier. |
| `date` | string | yes | Date to retrieve interval data for. |
| `interval` | string | yes | Requested interval granularity. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "string",
      "interval": "string",
      "intervals": [
        {}
      ],
      "lat": 1,
      "location_id": "string",
      "lon": 1,
      "tz": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string |  |
| `interval` | string |  |
| `intervals` | array<object> |  |
| `lat` | number |  |
| `location_id` | string |  |
| `lon` | number |  |
| `tz` | string |  |

## Native endpoint

Through the native OpenWeather API, this operation is `GET https://api.openweathermap.org/energy/2.0/location/:locationId/interval_data` (base URL `https://api.openweathermap.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-solar-interval-data.md) for the provider-specific parameters and requirements.

