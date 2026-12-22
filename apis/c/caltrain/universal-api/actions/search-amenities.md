# Caltrain: Search Amenities

Finds Caltrain amenities within map bounds.

```
POST https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/search-amenities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Caltrain `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/search-amenities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "west": "-122.40",
    "south": "37.75",
    "east": "-122.38",
    "north": "37.77"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/search-amenities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "west": "-122.40",
      "south": "37.75",
      "east": "-122.38",
      "north": "37.77"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `west` | number | yes | West longitude bound. Example: `-122.40`. |
| `south` | number | yes | South latitude bound. Example: `37.75`. |
| `east` | number | yes | East longitude bound. Example: `-122.38`. |
| `north` | number | yes | North latitude bound. Example: `37.77`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "field_amenity": [
        {}
      ],
      "field_website": [
        {}
      ],
      "geodata": [
        {}
      ],
      "id": [
        {}
      ],
      "name": [
        {}
      ],
      "osm_id": [
        {}
      ],
      "type": [
        {}
      ],
      "way": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `field_amenity` | array<object> |  |
| `field_website` | array<object> |  |
| `geodata` | array<object> |  |
| `id` | array<object> |  |
| `name` | array<object> |  |
| `osm_id` | array<object> |  |
| `type` | array<object> |  |
| `way` | array<object> |  |

## Native endpoint

Through the native Caltrain API, this operation is `GET /search/amenities/:west,:south,:east,:north` (base URL `https://www.caltrain.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-amenities.md) for the provider-specific parameters and requirements.

