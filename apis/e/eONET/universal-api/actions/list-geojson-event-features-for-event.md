# EONET: List GeoJSON Event Features for Event

Retrieves GeoJSON event features for an event from EONET.

```
POST https://connect.mindcloud.co/v2/universal/apps/eONET/actions/list-geojson-event-features-for-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EONET `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eONET/actions/list-geojson-event-features-for-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eONET/actions/list-geojson-event-features-for-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | string | yes | Unique EONET event ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "geometry": {
        "coordinates": [
          1
        ],
        "type": "string"
      },
      "properties": {
        "closed": "2026-05-07T12:00:00.000Z",
        "date": "2026-05-07T12:00:00.000Z",
        "description": "string",
        "id": "string",
        "link": "https://example.com",
        "magnitudeUnit": "string",
        "magnitudeValue": 1,
        "title": "string"
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `geometry.coordinates` | array<number> |  |
| `geometry.type` | string |  |
| `properties.closed` | date |  |
| `properties.date` | date |  |
| `properties.description` | string |  |
| `properties.id` | string |  |
| `properties.link` | string |  |
| `properties.magnitudeUnit` | string |  |
| `properties.magnitudeValue` | number |  |
| `properties.title` | string |  |
| `type` | string |  |

## Native endpoint

Through the native EONET API, this operation is `GET /events/:eventId/geojson` (base URL `https://eonet.gsfc.nasa.gov/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-geojson-event-features-for-event.md) for the provider-specific parameters and requirements.

