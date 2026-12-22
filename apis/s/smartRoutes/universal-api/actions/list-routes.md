# SmartRoutes: List Routes



```
POST https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/list-routes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartRoutes `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/list-routes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/list-routes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `updatedAtMin` | date | no | Minimum updated date and time for filtering. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actual_distance": 1,
      "completed_ts": "string",
      "created": "string",
      "date": "string",
      "dispatched": true,
      "distance": 1,
      "id": 1,
      "name": "Ava Chen",
      "operation_time": "string",
      "plan_id": 1,
      "started_timestamp": "string",
      "stops": 1,
      "total_time": "string",
      "travel_time": "string",
      "updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actual_distance` | number |  |
| `completed_ts` | string |  |
| `created` | string |  |
| `date` | string |  |
| `dispatched` | boolean |  |
| `distance` | number |  |
| `id` | number |  |
| `name` | string |  |
| `operation_time` | string |  |
| `plan_id` | number |  |
| `started_timestamp` | string |  |
| `stops` | number |  |
| `total_time` | string |  |
| `travel_time` | string |  |
| `updated` | string |  |

## Native endpoint

Through the native SmartRoutes API, this operation is `GET /routes` (base URL `https://api.smartroutes.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-routes.md) for the provider-specific parameters and requirements.

