# SmartRoutes: List Plans



```
POST https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/list-plans/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartRoutes `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/list-plans/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/list-plans/run', {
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
      "id": 1,
      "routes": [
        {}
      ],
      "totalTime": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | SmartRoutes plan identifier. |
| `routes` | array<object> | Routes currently included in the plan. |
| `totalTime` | number | Total time recorded on the plan. |

## Native endpoint

Through the native SmartRoutes API, this operation is `GET /plans` (base URL `https://api.smartroutes.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-plans.md) for the provider-specific parameters and requirements.

