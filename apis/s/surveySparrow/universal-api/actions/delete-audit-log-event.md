# SurveySparrow: Delete Audit Log Event

Deletes a subscribed audit log event from SurveySparrow.

```
POST https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/delete-audit-log-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SurveySparrow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/delete-audit-log-event/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/delete-audit-log-event/run', {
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
| `id` | number | yes | Id of event to be deleted |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SurveySparrow API returns.

## Native endpoint

Through the native SurveySparrow API, this operation is `DELETE /audit_logs/events/{{id}}` (base URL `https://api.surveysparrow.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-audit-log-event.md) for the provider-specific parameters and requirements.

