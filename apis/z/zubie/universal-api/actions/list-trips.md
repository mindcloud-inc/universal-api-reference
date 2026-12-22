# Zubie: List Trips

Retrieves trips from Zubie.

```
POST https://connect.mindcloud.co/v2/universal/apps/zubie/actions/list-trips/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zubie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zubie/actions/list-trips/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zubie/actions/list-trips/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `vehicle_key` | string | no | Filter results to a single vehicle. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "duration_seconds": 1,
      "end_point": {},
      "key": "string",
      "start_point": {},
      "user_key": "string",
      "vehicle_key": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `duration_seconds` | number |  |
| `end_point` | object |  |
| `key` | string |  |
| `start_point` | object |  |
| `user_key` | string |  |
| `vehicle_key` | string |  |

## Native endpoint

Through the native Zubie API, this operation is `GET /trips` (base URL `https://api.zubiecar.com/api/v2/zinc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-trips.md) for the provider-specific parameters and requirements.

