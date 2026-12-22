# PromptLayer Run Agent: Get Agent Execution Results

Retrieves execution results for a PromptLayer workflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/promptLayerRunAgent/actions/get-agent-execution-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PromptLayer Run Agent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/promptLayerRunAgent/actions/get-agent-execution-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowVersionExecutionId": "13158708"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/promptLayerRunAgent/actions/get-agent-execution-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflowVersionExecutionId": "13158708"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflowVersionExecutionId` | number | yes | The PromptLayer workflow execution ID returned by `Run Agent`. Example: `13158708`. |
| `returnAllOutputs` | boolean | no | Whether to return all output nodes instead of only the main output. Example: `true`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native PromptLayer Run Agent API returns.

## Native endpoint

Through the native PromptLayer Run Agent API, this operation is `GET /workflow-version-execution-results` (base URL `https://api.promptlayer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent-execution-results.md) for the provider-specific parameters and requirements.

