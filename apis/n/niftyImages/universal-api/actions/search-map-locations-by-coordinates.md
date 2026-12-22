# NiftyImages: Search Map Locations By Coordinates

Finds map locations in NiftyImages by coordinates.

```
POST https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/search-map-locations-by-coordinates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NiftyImages `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/search-map-locations-by-coordinates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com",
    "lat": 1,
    "lng": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/search-map-locations-by-coordinates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com",
      "lat": 1,
      "lng": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | NiftyImages map URL. |
| `lat` | number | yes | Latitude to search around. |
| `lng` | number | yes | Longitude to search around. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Address": "string",
      "Latitude": 1,
      "LocationID": "string",
      "Longitude": 1,
      "NiftyID": "string",
      "Properties": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Address` | string |  |
| `Latitude` | number |  |
| `LocationID` | string |  |
| `Longitude` | number |  |
| `NiftyID` | string |  |
| `Properties[]` | array<object> |  |
| `Properties[].Name` | string |  |
| `Properties[].Value` | string |  |

## Native endpoint

Through the native NiftyImages API, this operation is `GET /Maps/GetLocations` (base URL `https://api.niftyimages.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-map-locations-by-coordinates.md) for the provider-specific parameters and requirements.

