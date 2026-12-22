# Better Stack Telemetry: Remove Exploration Alert

Deletes an existing exploration alert from Better Stack Telemetry.

```
POST https://connect.mindcloud.co/v2/universal/apps/betterStackTelemetry/actions/remove-exploration-alert/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Better Stack Telemetry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterStackTelemetry/actions/remove-exploration-alert/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "explorationId": "746510",
    "id": "1857617807"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/betterStackTelemetry/actions/remove-exploration-alert/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "explorationId": "746510",
      "id": "1857617807"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `explorationId` | string | yes | The ID of the exploration that owns the alert. Example: `746510`. |
| `id` | string | yes | The ID of the alert to remove. Example: `1857617807`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Better Stack Telemetry API returns.

## Native endpoint

Through the native Better Stack Telemetry API, this operation is `DELETE /api/v2/explorations/:exploration_id/alerts/:id` (base URL `https://telemetry.betterstack.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-exploration-alert.md) for the provider-specific parameters and requirements.

