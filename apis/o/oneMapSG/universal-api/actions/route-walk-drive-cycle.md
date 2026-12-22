# OneMap SG: Route (Walk, Drive, or Cycle)

Retrieves a walking, driving, or cycling route from OneMap SG.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/route-walk-drive-cycle/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneMap SG `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/route-walk-drive-cycle/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "start": "1.319728,103.8421",
    "end": "1.319728905,103.8421581"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/route-walk-drive-cycle/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "start": "1.319728,103.8421",
      "end": "1.319728905,103.8421581"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | string | yes | The start location as latitude and longitude. Example: `1.319728,103.8421`. |
| `end` | string | yes | The destination location as latitude and longitude. Example: `1.319728905,103.8421581`. |
| `routeType` | string | no | The route type such as walk, drive, or cycle. Default: `walk`. Example: `walk`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "route_geometry": "string",
      "route_instructions": [
        {}
      ],
      "route_name": [
        "Ava Chen"
      ],
      "route_summary": {},
      "status": 1,
      "status_message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `route_geometry` | string |  |
| `route_instructions` | array<object> |  |
| `route_name` | array<string> |  |
| `route_summary` | object |  |
| `status` | number |  |
| `status_message` | string |  |

## Native endpoint

Through the native OneMap SG API, this operation is `GET /api/public/routingsvc/route` (base URL `https://www.onemap.gov.sg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/route-walk-drive-cycle.md) for the provider-specific parameters and requirements.

