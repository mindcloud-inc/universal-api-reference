# OpenWeather: Reverse Geocode Coordinates

Finds OpenWeather locations by geographic coordinates.

```
POST https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/reverse-geocode-coordinates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/reverse-geocode-coordinates/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/reverse-geocode-coordinates/run', {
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
| `lat` | number | yes | Latitude to reverse geocode. |
| `lon` | number | yes | Longitude to reverse geocode. |
| `limit` | number | no | Maximum number of nearby locations to return. Default: `5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "lat": 1,
      "local_names": {},
      "lon": 1,
      "name": "Ava Chen",
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `lat` | number |  |
| `local_names` | object |  |
| `lon` | number |  |
| `name` | string |  |
| `state` | string |  |

## Native endpoint

Through the native OpenWeather API, this operation is `GET /geo/1.0/reverse` (base URL `https://api.openweathermap.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reverse-geocode-coordinates.md) for the provider-specific parameters and requirements.

