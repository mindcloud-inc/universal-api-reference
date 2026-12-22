# USGS Earthquake Hazards: Get Earthquake By Event ID

Finds an earthquake in USGS Earthquake Hazards by event ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/uSGSEarthquakeHazards/actions/get-earthquake-by-event-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a USGS Earthquake Hazards `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uSGSEarthquakeHazards/actions/get-earthquake-by-event-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventid": "us7000pn9s"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uSGSEarthquakeHazards/actions/get-earthquake-by-event-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventid": "us7000pn9s"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventid` | string | yes | USGS event identifier to retrieve. Example: `us7000pn9s`. |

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
      "id": "string",
      "properties": {
        "detail": "string",
        "mag": 1,
        "place": "string",
        "status": "string",
        "time": "2026-05-07T12:00:00.000Z",
        "title": "string",
        "tsunami": 1,
        "type": "string",
        "updated": "2026-05-07T12:00:00.000Z",
        "url": "https://example.com"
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
| `geometry` | object | GeoJSON point geometry. |
| `geometry.coordinates` | array<number> | Longitude, latitude, and depth coordinates. |
| `geometry.type` | string | GeoJSON geometry type. |
| `id` | string | USGS event identifier. |
| `properties` | object | Earthquake event properties. |
| `properties.detail` | string | USGS detail feed URL for the event. |
| `properties.mag` | number | Earthquake magnitude. |
| `properties.place` | string | Event location description. |
| `properties.status` | string | Event review status. |
| `properties.time` | date | Event origin time. |
| `properties.title` | string | Human-readable event title. |
| `properties.tsunami` | number | Tsunami flag reported by USGS. |
| `properties.type` | string | Event type. |
| `properties.updated` | date | Last update time for the event. |
| `properties.url` | string | USGS event detail URL. |
| `type` | string | GeoJSON object type for the returned earthquake feature. |

## Native endpoint

Through the native USGS Earthquake Hazards API, this operation is `GET /fdsnws/event/1/query` (base URL `https://earthquake.usgs.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-earthquake-by-event-id.md) for the provider-specific parameters and requirements.

