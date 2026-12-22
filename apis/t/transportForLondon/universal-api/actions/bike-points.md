# Transport for London: List Bike Points

Retrieves bike points from Transport for London.

```
POST https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/bike-points/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transport for London `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/bike-points/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/bike-points/run', {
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
      "additionalProperties": [
        {}
      ],
      "commonName": "Ava Chen",
      "id": "string",
      "lat": 1,
      "lon": 1,
      "placeType": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additionalProperties` | array<object> |  |
| `commonName` | string |  |
| `id` | string |  |
| `lat` | number |  |
| `lon` | number |  |
| `placeType` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Transport for London API, this operation is `GET /BikePoint` (base URL `https://api.tfl.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bike-points.md) for the provider-specific parameters and requirements.

