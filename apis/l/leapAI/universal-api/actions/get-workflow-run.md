# Leap AI: Get Workflow Run

Retrieves a workflow run from Leap AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/leapAI/actions/get-workflow-run/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leap AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leapAI/actions/get-workflow-run/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowRunId": "runv2_8R8jNYkpBVLI4FqCJiJ5"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leapAI/actions/get-workflow-run/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflowRunId": "runv2_8R8jNYkpBVLI4FqCJiJ5"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflowRunId` | string | yes | The runv2_ identifier of the workflow run to retrieve. Example: `runv2_8R8jNYkpBVLI4FqCJiJ5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "error": "string",
      "id": "string",
      "result": {},
      "status": "string",
      "version_id": "string",
      "workflow_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string | Workflow run creation timestamp. |
| `error` | string | Error message when the run fails or null otherwise. |
| `id` | string | Workflow run identifier. |
| `result` | object | Workflow result payload object or null. |
| `status` | string | Current workflow run status. |
| `version_id` | string | Workflow version identifier. |
| `workflow_id` | string | Published workflow identifier. |

## Native endpoint

Through the native Leap AI API, this operation is `GET /v2/runs/:workflowRunId` (base URL `https://api.workflows.tryleap.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workflow-run.md) for the provider-specific parameters and requirements.

