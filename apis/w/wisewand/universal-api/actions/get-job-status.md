# Wisewand: Get job status

Retrieves a job status from your Wisewand workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/get-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wisewand `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/get-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "test-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/get-job-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "test-id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The job ID Default: `test-id`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completed_at": "string",
      "created_at": "string",
      "error": "string",
      "id": "string",
      "logs": "string",
      "name": "Ava Chen",
      "result": "string",
      "status": "string",
      "step": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completed_at` | string |  |
| `created_at` | string |  |
| `error` | string |  |
| `id` | string |  |
| `logs` | string |  |
| `name` | string |  |
| `result` | string |  |
| `status` | string |  |
| `step` | string |  |

## Native endpoint

Through the native Wisewand API, this operation is `GET /v1/jobs/:id` (base URL `https://api.wisewand.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-status.md) for the provider-specific parameters and requirements.

