# Orq.ai: Get Agent Response

Retrieves an agent response from Orq.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/orqai/actions/get-agent-response/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orq.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orqai/actions/get-agent-response/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentKey": "agent_test_key",
    "taskId": "task_test_id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orqai/actions/get-agent-response/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentKey": "agent_test_key",
      "taskId": "task_test_id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentKey` | string | yes | Agent Key from the Orq.ai path parameter. Example: `agent_test_key`. |
| `taskId` | string | yes | Task ID from the Orq.ai path parameter. Example: `task_test_id`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "model": "string",
      "output": [
        {
          "messageId": "string",
          "metadata": {
            "choice": {
              "index": 1,
              "message": {
                "content": "string",
                "role": "string"
              }
            }
          },
          "parts": [
            {
              "kind": "string",
              "text": "string"
            }
          ],
          "role": "string"
        }
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `model` | string |  |
| `output[].messageId` | string |  |
| `output[].metadata.choice.index` | number |  |
| `output[].metadata.choice.message.content` | string |  |
| `output[].metadata.choice.message.role` | string |  |
| `output[].parts[].kind` | string |  |
| `output[].parts[].text` | string |  |
| `output[].role` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Orq.ai API, this operation is `GET /v2/agents/[:agent_key]/responses/[:task_id]` (base URL `https://api.orq.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent-response.md) for the provider-specific parameters and requirements.

