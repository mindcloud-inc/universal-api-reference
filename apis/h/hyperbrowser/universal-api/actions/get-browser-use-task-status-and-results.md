# Hyperbrowser: Get Browser Use Task Status and Results



```
POST https://connect.mindcloud.co/v2/universal/apps/hyperbrowser/actions/get-browser-use-task-status-and-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hyperbrowser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperbrowser/actions/get-browser-use-task-status-and-results/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperbrowser/actions/get-browser-use-task-status-and-results/run', {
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
| `id` | string | yes | Browser Use task identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "error": "string",
      "jobId": "string",
      "jobParams": {},
      "liveDomain": "string",
      "liveUrl": "https://example.com",
      "metadata": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `error` | string |  |
| `jobId` | string |  |
| `jobParams` | object |  |
| `liveDomain` | string |  |
| `liveUrl` | string |  |
| `metadata` | object |  |
| `status` | string |  |

## Native endpoint

Through the native Hyperbrowser API, this operation is `GET /api/task/browser-use/:id` (base URL `https://api.hyperbrowser.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-browser-use-task-status-and-results.md) for the provider-specific parameters and requirements.

