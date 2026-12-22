# SmartRoutes: Get Plan



```
POST https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/get-plan/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartRoutes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/get-plan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/get-plan/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID of the plan to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dispatched": true,
      "id": "string",
      "routes": [
        {}
      ],
      "totalTime": 1,
      "unserved": [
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
| `dispatched` | boolean | Whether the plan has been dispatched. |
| `id` | string | SmartRoutes plan identifier. |
| `routes` | array<object> | Routes attached to the plan. |
| `totalTime` | number | Total planned time returned by SmartRoutes. |
| `unserved` | array<object> | Unserved stops attached to the plan. |

## Native endpoint

Through the native SmartRoutes API, this operation is `GET /plans/:id` (base URL `https://api.smartroutes.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-plan.md) for the provider-specific parameters and requirements.

