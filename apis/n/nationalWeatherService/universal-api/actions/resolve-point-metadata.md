# National Weather Service: Resolve Point Metadata

Retrieves point metadata from National Weather Service by coordinates.

```
POST https://connect.mindcloud.co/v2/universal/apps/nationalWeatherService/actions/resolve-point-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a National Weather Service `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nationalWeatherService/actions/resolve-point-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "latitude": "39.7456",
    "longitude": "-97.0892"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nationalWeatherService/actions/resolve-point-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "latitude": "39.7456",
      "longitude": "-97.0892"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `latitude` | number | yes | Latitude in decimal degrees. Example: `39.7456`. |
| `longitude` | number | yes | Longitude in decimal degrees. Example: `-97.0892`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "geometry": {},
      "id": "https://example.com",
      "properties": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `geometry` | object |  |
| `id` | string |  |
| `properties` | object |  |
| `type` | string |  |

## Native endpoint

Through the native National Weather Service API, this operation is `GET /points/:latitude,:longitude` (base URL `https://api.weather.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/resolve-point-metadata.md) for the provider-specific parameters and requirements.

