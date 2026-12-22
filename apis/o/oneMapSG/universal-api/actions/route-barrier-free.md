# OneMap SG: Route (Barrier-Free)

Retrieves a barrier-free route from OneMap SG.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/route-barrier-free/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneMap SG `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/route-barrier-free/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "start": "1.2871536,103.8147604",
    "end": "1.2874700,103.8183600"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/route-barrier-free/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "start": "1.2871536,103.8147604",
      "end": "1.2874700,103.8183600"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | string | yes | The start location as latitude and longitude. Example: `1.2871536,103.8147604`. |
| `end` | string | yes | The destination location as latitude and longitude. Example: `1.2874700,103.8183600`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "legs": [
        {}
      ],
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
| `legs` | array<object> | The route leg breakdown returned by the barrier-free service. |
| `route_geometry` | string | The encoded route geometry returned by the barrier-free routing service. |
| `route_instructions` | array<object> | The step-by-step barrier-free route instructions. |
| `route_name` | array<string> | The route segment names returned by OneMap. |
| `route_summary` | object | The total distance and time summary for the route. |
| `status` | number | The numeric route status returned by OneMap. |
| `status_message` | string | The provider status message for the barrier-free route request. |

## Native endpoint

Through the native OneMap SG API, this operation is `GET /api/bfa/routingsvc/route` (base URL `https://www.onemap.gov.sg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/route-barrier-free.md) for the provider-specific parameters and requirements.

