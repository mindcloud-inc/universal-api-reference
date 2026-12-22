# Dify: Get Workflow Run Detail

Retrieves workflow run details from Dify.

```
POST https://connect.mindcloud.co/v2/universal/apps/dify/actions/get-workflow-run-detail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dify/actions/get-workflow-run-detail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowRunId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dify/actions/get-workflow-run-detail/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflowRunId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflowRunId` | string | yes | Workflow run ID to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "elapsedTime": 1,
      "error": "string",
      "finishedAt": 1,
      "id": "string",
      "inputs": {},
      "outputs": {},
      "status": "string",
      "totalSteps": 1,
      "totalTokens": 1,
      "workflowId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number |  |
| `elapsedTime` | number |  |
| `error` | string |  |
| `finishedAt` | number |  |
| `id` | string |  |
| `inputs` | object |  |
| `outputs` | object |  |
| `status` | string |  |
| `totalSteps` | number |  |
| `totalTokens` | number |  |
| `workflowId` | string |  |

## Native endpoint

Through the native Dify API, this operation is `GET /workflows/run/:workflow_run_id` (base URL `https://api.dify.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workflow-run-detail.md) for the provider-specific parameters and requirements.

