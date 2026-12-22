# Mona AI: Get Agent Response

Gets a response from a Mona AI agent.

```
POST https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-agent-response/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mona AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-agent-response/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": "string",
    "permission": "string",
    "prompt": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-agent-response/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentId": "string",
      "permission": "string",
      "prompt": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `additional_info` | string | no | Optional additional context for the agent request. |
| `agentId` | string | yes | Mona agent identifier to execute. |
| `document_link` | string | no | Optional document link to include with the agent request. |
| `document_name` | string | no | Optional document name to include with the agent request. |
| `language_code` | string | no | Language code for the agent response; docs default to DE. |
| `permission` | string | yes | Mona permission string for agent execution; docs show executeAgents for this endpoint. |
| `prompt` | string | yes | Prompt to send to the agent. |
| `session_id` | string | no | Agent session identifier. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Mona AI API returns.

## Native endpoint

Through the native Mona AI API, this operation is `POST /agent/getAgentResponse` (base URL `https://api.mona-ai.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent-response.md) for the provider-specific parameters and requirements.

