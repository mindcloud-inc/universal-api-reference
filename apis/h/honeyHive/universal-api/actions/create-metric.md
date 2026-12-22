# HoneyHive: Create Metric

Creates a new metric in HoneyHive.

```
POST https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/create-metric/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HoneyHive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/create-metric/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "task": "string",
    "type": "string",
    "description": "string",
    "returnType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/create-metric/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "task": "string",
      "type": "string",
      "description": "string",
      "returnType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Metric name. |
| `task` | string | yes | Metric task. |
| `type` | string | yes | Metric type. |
| `description` | string | yes | Metric description. |
| `returnType` | string | yes | Metric return type. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native HoneyHive API returns.

## Native endpoint

Through the native HoneyHive API, this operation is `POST /metrics` (base URL `https://api.honeyhive.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-metric.md) for the provider-specific parameters and requirements.

