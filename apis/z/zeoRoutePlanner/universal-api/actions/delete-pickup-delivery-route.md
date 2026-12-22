# Zeo Route Planner: Delete Pickup Delivery Route

Deletes a pickup delivery route from Zeo Route Planner.

```
POST https://connect.mindcloud.co/v2/universal/apps/zeoRoutePlanner/actions/delete-pickup-delivery-route/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zeo Route Planner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeoRoutePlanner/actions/delete-pickup-delivery-route/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zeoRoutePlanner/actions/delete-pickup-delivery-route/run', {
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
| `driverId` | number | yes | Driver id of the pickup delivery route. |
| `routeId` | number | yes | Pickup delivery route id. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Zeo Route Planner API returns.

## Native endpoint

Through the native Zeo Route Planner API, this operation is `DELETE /api/v6/routes/:route_id` (base URL `https://zeorouteplanner.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-pickup-delivery-route.md) for the provider-specific parameters and requirements.

