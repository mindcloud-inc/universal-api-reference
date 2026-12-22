# OpenWeather: Get Fire Weather Map Tile

Retrieves a fire weather map tile from OpenWeather.

```
POST https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-fire-weather-map-tile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-fire-weather-map-tile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "apiKey": "string",
    "x": "string",
    "y": "string",
    "z": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-fire-weather-map-tile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "apiKey": "string",
      "x": "string",
      "y": "string",
      "z": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `apiKey` | string | yes | OpenWeather API key injected from the app connection. |
| `date` | string | no | Map date timestamp when required by provider contract. |
| `x` | string | yes | Tile X coordinate. |
| `y` | string | yes | Tile Y coordinate. |
| `z` | string | yes | Tile zoom level. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "string",
      "tileUrl": "https://example.com",
      "x": "string",
      "y": "string",
      "z": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string |  |
| `tileUrl` | string |  |
| `x` | string |  |
| `y` | string |  |
| `z` | string |  |

## Native endpoint

Through the native OpenWeather API, this operation is `GET https://maps.openweathermap.org/maps/2.0/fwi/:z/:x/:y` (base URL `https://api.openweathermap.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-fire-weather-map-tile.md) for the provider-specific parameters and requirements.

