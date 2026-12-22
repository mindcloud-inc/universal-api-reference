# Transport for London: Find Nearby Stop Points

Finds nearby stop points in Transport for London.

```
POST https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/nearby-stop-points/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transport for London `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/nearby-stop-points/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stopTypes": "string",
    "locationLat": 1,
    "locationLon": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/nearby-stop-points/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stopTypes": "string",
      "locationLat": 1,
      "locationLon": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stopTypes` | string | yes | Comma-separated stop types to return. Valid values are available from StopPoint/Meta/StopTypes. |
| `locationLat` | number | yes | Latitude for the center of the search. |
| `locationLon` | number | yes | Longitude for the center of the search. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `radius` | number | no | Search radius in metres. TfL defaults this to 200 when omitted. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "centrePoint": [
        1
      ],
      "pageSize": 1,
      "stopPoints": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `centrePoint` | array<number> |  |
| `pageSize` | number |  |
| `stopPoints` | array<object> |  |
| `total` | number |  |

## Native endpoint

Through the native Transport for London API, this operation is `GET /StopPoint` (base URL `https://api.tfl.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/nearby-stop-points.md) for the provider-specific parameters and requirements.

