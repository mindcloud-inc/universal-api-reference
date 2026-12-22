# Zeo Route Planner: Get Route Optimized Info

Retrieves optimized route details from Zeo Route Planner.

```
POST https://connect.mindcloud.co/v2/universal/apps/zeoRoutePlanner/actions/get-route-optimized-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zeo Route Planner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeoRoutePlanner/actions/get-route-optimized-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "driverId": 1,
    "routeId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zeoRoutePlanner/actions/get-route-optimized-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "driverId": 1,
      "routeId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `driverId` | number | yes | Driver id of the route. |
| `routeId` | number | yes | Route id to fetch optimized information for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "legs": [
        {}
      ],
      "optimized": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `legs` | array<object> | Optimized route legs including distance, duration, and stop order details. |
| `optimized` | boolean | Whether the route is optimized. |

## Native endpoint

Through the native Zeo Route Planner API, this operation is `GET /api/v5/routes/:route_id/optimize_route` (base URL `https://zeorouteplanner.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-route-optimized-info.md) for the provider-specific parameters and requirements.

