# Loqate: Reverse Geocode International Coordinates

Reverse geocodes international coordinates with Loqate.

```
POST https://connect.mindcloud.co/v2/universal/apps/loqate/actions/reverse-geocode-international-coordinates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loqate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loqate/actions/reverse-geocode-international-coordinates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "latitude": 1,
    "longitude": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loqate/actions/reverse-geocode-international-coordinates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "latitude": 1,
      "longitude": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `latitude` | number | yes | The latitude for the reverse geocode. |
| `longitude` | number | yes | The longitude for the reverse geocode. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": "string",
      "countryCode": "string",
      "distance": 1,
      "latitude": 1,
      "longitude": 1,
      "postalCode": "string",
      "province": "string",
      "streetName": "Ava Chen",
      "streetNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string |  |
| `countryCode` | string |  |
| `distance` | number |  |
| `latitude` | number |  |
| `longitude` | number |  |
| `postalCode` | string |  |
| `province` | string |  |
| `streetName` | string |  |
| `streetNumber` | string |  |

## Native endpoint

Through the native Loqate API, this operation is `GET /Geocoding/International/ReverseGeocode/v2.00/json6.ws` (base URL `https://api.addressy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reverse-geocode-international-coordinates.md) for the provider-specific parameters and requirements.

