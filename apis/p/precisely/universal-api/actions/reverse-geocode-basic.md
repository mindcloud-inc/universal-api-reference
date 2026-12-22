# Precisely: Reverse Geocode (Basic)

Retrieves address details from Precisely for a coordinate.

```
POST https://connect.mindcloud.co/v2/universal/apps/precisely/actions/reverse-geocode-basic/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Precisely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/precisely/actions/reverse-geocode-basic/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "x": 1,
    "y": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/precisely/actions/reverse-geocode-basic/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "x": 1,
      "y": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `x` | number | yes | Longitude in degrees, for example: -79.391165. |
| `y` | number | yes | Latitude in degrees, for example: 43.643469. |
| `country` | string | no | ISO country code or country name. |
| `coordSysName` | string | no | Coordinate system to convert the geometry to, in codespace:code format, for example EPSG:4326. |
| `distance` | number | no | Search radius around the input coordinates. |
| `distanceUnits` | string | no | Unit of measurement for the search distance. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {
        "areaName1": "Ava Chen",
        "areaName2": "Ava Chen",
        "areaName3": "Ava Chen",
        "areaName4": "Ava Chen",
        "country": "string",
        "customFields": {
          "GENERIC_FIELD_1": "string",
          "REVERSE_GEOCODE_DISTANCE": "string",
          "REVERSE_GEOCODE_DISTANCE_UNIT": "string"
        }
      },
      "geometry": {
        "coordinates": [
          1
        ],
        "type": "string"
      },
      "precisionCode": "string",
      "precisionLevel": 1,
      "ranges": [
        {}
      ],
      "sourceDictionary": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address.areaName1` | string | Top-level administrative area, typically state or province. |
| `address.areaName2` | string | Secondary administrative area, typically county or district. |
| `address.areaName3` | string | City or locality name. |
| `address.areaName4` | string | Sub-city locality or neighborhood name. |
| `address.country` | string | Country code or country name. |
| `address.customFields.GENERIC_FIELD_1` | string | Provider-specific location identifier returned by Precisely. |
| `address.customFields.REVERSE_GEOCODE_DISTANCE` | string | Distance from the input point to the matched location. |
| `address.customFields.REVERSE_GEOCODE_DISTANCE_UNIT` | string | Unit used for the reverse-geocode distance. |
| `geometry.coordinates` | array<number> | Longitude and latitude coordinates. |
| `geometry.type` | string | GeoJSON geometry type. |
| `precisionCode` | string | Precisely precision code for the reverse geocode match. |
| `precisionLevel` | number | Matched precision level returned for the candidate. |
| `ranges` | array<object> | Range metadata returned for the candidate. |
| `sourceDictionary` | string | Precisely source dictionary identifier. |

## Native endpoint

Through the native Precisely API, this operation is `GET /geocode/v1/basic/reverseGeocode` (base URL `https://api.precisely.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reverse-geocode-basic.md) for the provider-specific parameters and requirements.

