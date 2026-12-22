# USGS Earthquake Hazards: Get Significant Earthquakes Past Month

Retrieves significant earthquakes from the past 30 days.

```
POST https://connect.mindcloud.co/v2/universal/apps/uSGSEarthquakeHazards/actions/get-significant-earthquakes-past-month/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a USGS Earthquake Hazards `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uSGSEarthquakeHazards/actions/get-significant-earthquakes-past-month/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uSGSEarthquakeHazards/actions/get-significant-earthquakes-past-month/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "features": [
        {
          "geometry": {
            "coordinates": [
              1
            ]
          },
          "id": "string",
          "properties": {
            "mag": 1,
            "place": "string",
            "time": 1,
            "title": "string"
          }
        }
      ],
      "metadata": {
        "count": 1,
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
| `features` | array<object> |  |
| `features[].geometry.coordinates` | array<number> |  |
| `features[].id` | string |  |
| `features[].properties.mag` | number |  |
| `features[].properties.place` | string |  |
| `features[].properties.time` | number |  |
| `features[].properties.title` | string |  |
| `metadata` | object |  |
| `metadata.count` | number |  |
| `metadata.title` | string |  |
| `type` | string |  |

## Native endpoint

Through the native USGS Earthquake Hazards API, this operation is `GET /earthquakes/feed/v1.0/summary/significant_month.geojson` (base URL `https://earthquake.usgs.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-significant-earthquakes-past-month.md) for the provider-specific parameters and requirements.

