# Datadog: Validate Monitor

Validates a monitor configuration in Datadog.

```
POST https://connect.mindcloud.co/v2/universal/apps/datadog/actions/validate-monitor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datadog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datadog/actions/validate-monitor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datadog/actions/validate-monitor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `message` | string | no | Notification message to validate. |
| `name` | string | no | Human-readable monitor name to validate. |
| `options` | object | no | Monitor options object to validate. |
| `priority` | number | no | Alert severity from 1 (high) to 5 (low). |
| `query` | string | yes | Monitor query expression to validate. |
| `restrictedRoles[]` | array<string> | no | Role IDs allowed to edit the monitor. |
| `tags[]` | array<string> | no | Tags associated with the monitor. |
| `type` | string | no | Datadog monitor type. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Datadog API returns.

## Native endpoint

Through the native Datadog API, this operation is `POST /api/v1/monitor/validate` (base URL `https://api.us5.datadoghq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-monitor.md) for the provider-specific parameters and requirements.

