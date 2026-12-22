# NextBus: List Vehicle Locations

Retrieves changed vehicle locations from NextBus.

```
POST https://connect.mindcloud.co/v2/universal/apps/nextBus/actions/list-vehicle-locations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NextBus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextBus/actions/list-vehicle-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agencyTag": "glendale",
    "routeTag": "01",
    "sinceTime": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nextBus/actions/list-vehicle-locations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agencyTag": "glendale",
      "routeTag": "01",
      "sinceTime": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agencyTag` | string | yes | Default: `glendale`. |
| `routeTag` | string | yes | Default: `01`. |
| `sinceTime` | string | yes | Last returned vehicle location timestamp in milliseconds since epoch. Use 0 for recent vehicles. Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dirTag": "string",
      "heading": "string",
      "id": "string",
      "lat": "string",
      "lon": "string",
      "predictable": "string",
      "routeTag": "string",
      "secsSinceReport": "string",
      "speedKmHr": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dirTag` | string |  |
| `heading` | string |  |
| `id` | string |  |
| `lat` | string |  |
| `lon` | string |  |
| `predictable` | string |  |
| `routeTag` | string |  |
| `secsSinceReport` | string |  |
| `speedKmHr` | string |  |

## Native endpoint

Through the native NextBus API, this operation is `GET /publicXMLFeed` (base URL `https://retro.umoiq.com/service`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-vehicle-locations.md) for the provider-specific parameters and requirements.

