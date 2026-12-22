# Kelloo: Get Work Item

Retrieves a work item from Kelloo.

```
POST https://connect.mindcloud.co/v2/universal/apps/kelloo/actions/get-work-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kelloo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kelloo/actions/get-work-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scenarioId": "430",
    "id": "19162"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kelloo/actions/get-work-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scenarioId": "430",
      "id": "19162"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scenarioId` | string | yes | The Kelloo scenario ID that owns the work item. Example: `430`. |
| `id` | string | yes | The Kelloo work item ID to retrieve. Example: `19162`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Kelloo API returns.

## Native endpoint

Through the native Kelloo API, this operation is `GET /WorkItem` (base URL `https://plan.kelloo.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-work-item.md) for the provider-specific parameters and requirements.

