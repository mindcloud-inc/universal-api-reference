# Caltrain: List Stop Amenities

Retrieves amenities for a Caltrain stop.

```
POST https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/list-stop-amenities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Caltrain `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/list-stop-amenities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stopId": "70021"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/list-stop-amenities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stopId": "70021"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stopId` | string | yes | Caltrain stop identifier such as 70021 or 22nd_street. Example: `70021`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fieldAmenity": [
        {
          "value": "string"
        }
      ],
      "geodata": [
        {
          "bottom": 1,
          "geohash": "string",
          "geoType": "string",
          "lat": 1,
          "latlon": "string",
          "left": 1,
          "lon": 1,
          "right": 1,
          "top": 1,
          "value": "string"
        }
      ],
      "id": [
        {
          "value": "string"
        }
      ],
      "name": [
        {
          "value": "Ava Chen"
        }
      ],
      "osmEditLink": [
        {
          "uri": "https://example.com"
        }
      ],
      "osmId": [
        {
          "value": "string"
        }
      ],
      "osmViewLink": [
        {
          "uri": "https://example.com"
        }
      ],
      "type": [
        {
          "targetId": "string"
        }
      ],
      "way": [
        {
          "value": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fieldAmenity[].value` | string |  |
| `geodata[].bottom` | number |  |
| `geodata[].geohash` | string |  |
| `geodata[].geoType` | string |  |
| `geodata[].lat` | number |  |
| `geodata[].latlon` | string |  |
| `geodata[].left` | number |  |
| `geodata[].lon` | number |  |
| `geodata[].right` | number |  |
| `geodata[].top` | number |  |
| `geodata[].value` | string |  |
| `id[].value` | string |  |
| `name[].value` | string |  |
| `osmEditLink[].uri` | string |  |
| `osmId[].value` | string |  |
| `osmViewLink[].uri` | string |  |
| `type[].targetId` | string |  |
| `way[].value` | string |  |

## Native endpoint

Through the native Caltrain API, this operation is `GET /gtfs/stops/:stopId/amenities` (base URL `https://www.caltrain.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-stop-amenities.md) for the provider-specific parameters and requirements.

