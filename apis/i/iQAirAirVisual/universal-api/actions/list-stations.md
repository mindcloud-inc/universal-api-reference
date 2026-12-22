# IQAir AirVisual: List Stations



```
POST https://connect.mindcloud.co/v2/universal/apps/iQAirAirVisual/actions/list-stations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IQAir AirVisual `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iQAirAirVisual/actions/list-stations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "city": "Beijing",
    "state": "Beijing",
    "country": "China"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iQAirAirVisual/actions/list-stations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "city": "Beijing",
      "state": "Beijing",
      "country": "China"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `city` | string | yes | City name exactly as returned by the List Cities action. Example: `Beijing`. |
| `state` | string | yes | State name exactly as returned by the List States action. Example: `Beijing`. |
| `country` | string | yes | Country name exactly as returned by the List Countries action. Example: `China`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "location": {
        "coordinates": [
          1
        ],
        "type": "string"
      },
      "station": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `location` | object | Geospatial location payload for the station. |
| `location.coordinates` | array<number> | Longitude and latitude coordinates in GeoJSON order. |
| `location.type` | string | GeoJSON geometry type. |
| `station` | string | Station display name. |

## Native endpoint

Through the native IQAir AirVisual API, this operation is `GET /v2/stations` (base URL `https://api.airvisual.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-stations.md) for the provider-specific parameters and requirements.

