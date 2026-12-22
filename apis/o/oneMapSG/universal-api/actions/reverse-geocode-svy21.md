# OneMap SG: Reverse Geocode (SVY21 Coordinates)

Retrieves an address from OneMap SG by SVY21 coordinates.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/reverse-geocode-svy21/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneMap SG `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/reverse-geocode-svy21/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "location": "24291.97788882387,31373.0117224489"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/reverse-geocode-svy21/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "location": "24291.97788882387,31373.0117224489"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `location` | string | yes | SVY21 X and Y coordinates as a comma-separated pair. Example: `24291.97788882387,31373.0117224489`. |
| `buffer` | number | no | The search buffer around the location. Default: `40`. Example: `40`. |
| `addressType` | string | no | The address type to include in the reverse geocode response. Default: `All`. Example: `All`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "GeocodeInfo": [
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
| `GeocodeInfo` | array<object> |  |

## Native endpoint

Through the native OneMap SG API, this operation is `GET /api/public/revgeocodexy` (base URL `https://www.onemap.gov.sg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reverse-geocode-svy21.md) for the provider-specific parameters and requirements.

