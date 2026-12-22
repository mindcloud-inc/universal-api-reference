# EONET: List GeoJSON Event Features

Retrieves GeoJSON event features from EONET.

```
POST https://connect.mindcloud.co/v2/universal/apps/eONET/actions/list-geojson-event-features/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EONET `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eONET/actions/list-geojson-event-features/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eONET/actions/list-geojson-event-features/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string | no | Filter events by status: open, closed, or all. |
| `source` | string | no | Filter by source ID. Comma-separated values act as OR. |
| `category` | string | no | Filter by category ID. Comma-separated values act as OR. |
| `days` | number | no | Return events from the last N days, including today. |
| `start` | date | no | Return events on or after this date (YYYY-MM-DD). |
| `end` | date | no | Return events on or before this date (YYYY-MM-DD). |
| `bbox` | string | no | Bounding box as upper-left lon,lat and lower-right lon,lat. |
| `magId` | string | no | Filter by magnitude type ID. |
| `magMin` | number | no | Minimum magnitude value. |
| `magMax` | number | no | Maximum magnitude value. |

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
        "categories": [
          {
            "id": "string",
            "title": "string"
          }
        ],
        "closed": "2026-05-07T12:00:00.000Z",
        "date": "2026-05-07T12:00:00.000Z",
        "description": "string",
        "id": "string",
        "link": "https://example.com",
        "magnitudeUnit": "string",
        "magnitudeValue": 1,
        "sources": [
          {
            "id": "string",
            "url": "https://example.com"
          }
        ],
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
| `properties.categories` | array<object> |  |
| `properties.categories[].id` | string |  |
| `properties.categories[].title` | string |  |
| `properties.closed` | date |  |
| `properties.date` | date |  |
| `properties.description` | string |  |
| `properties.id` | string |  |
| `properties.link` | string |  |
| `properties.magnitudeUnit` | string |  |
| `properties.magnitudeValue` | number |  |
| `properties.sources` | array<object> |  |
| `properties.sources[].id` | string |  |
| `properties.sources[].url` | string |  |
| `properties.title` | string |  |
| `type` | string |  |

## Native endpoint

Through the native EONET API, this operation is `GET /events/geojson` (base URL `https://eonet.gsfc.nasa.gov/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-geojson-event-features.md) for the provider-specific parameters and requirements.

