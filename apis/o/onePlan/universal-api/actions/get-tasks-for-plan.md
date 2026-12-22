# OnePlan: Get Tasks For Plan

Retrieves tasks for a plan from OnePlan.

```
POST https://connect.mindcloud.co/v2/universal/apps/onePlan/actions/get-tasks-for-plan/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OnePlan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onePlan/actions/get-tasks-for-plan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onePlan/actions/get-tasks-for-plan/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `BuiltInField` | string | no | Optional built-in field query parameter from the docs. |
| `FilterField` | string | no | Optional filter field query parameter from the docs. |
| `FilterValue` | string | no | Optional filter value query parameter from the docs. |
| `HasUpdates` | string | no | Optional flag to filter tasks with updates. |
| `id` | string | yes | Plan identifier from the path. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native OnePlan API returns.

## Native endpoint

Through the native OnePlan API, this operation is `GET /workplan/{id}/tasks` (base URL `https://my.oneplan.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tasks-for-plan.md) for the provider-specific parameters and requirements.

