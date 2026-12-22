# HoneyHive: Get Metrics

Retrieves a list of metrics from HoneyHive.

```
POST https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HoneyHive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectName` | string | yes | Project name associated with metrics. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "childMetrics": [
        {}
      ],
      "codeSnippet": "string",
      "criteria": "string",
      "description": "string",
      "enabledInProd": true,
      "eventName": "Ava Chen",
      "eventType": "string",
      "id": "string",
      "modelName": "Ava Chen",
      "modelProvider": "string",
      "name": "Ava Chen",
      "needsGroundTruth": true,
      "passWhen": true,
      "prompt": "string",
      "returnType": "string",
      "task": "string",
      "threshold": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `childMetrics` | array<object> |  |
| `codeSnippet` | string |  |
| `criteria` | string |  |
| `description` | string |  |
| `enabledInProd` | boolean |  |
| `eventName` | string |  |
| `eventType` | string |  |
| `id` | string |  |
| `modelName` | string |  |
| `modelProvider` | string |  |
| `name` | string |  |
| `needsGroundTruth` | boolean |  |
| `passWhen` | boolean |  |
| `prompt` | string |  |
| `returnType` | string |  |
| `task` | string |  |
| `threshold` | object |  |
| `type` | string |  |

## Native endpoint

Through the native HoneyHive API, this operation is `GET /metrics` (base URL `https://api.honeyhive.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-metrics.md) for the provider-specific parameters and requirements.

