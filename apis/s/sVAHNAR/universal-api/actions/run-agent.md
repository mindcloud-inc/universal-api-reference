# SVAHNAR: Run Agent

Runs an agent in SVAHNAR.

```
POST https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/run-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SVAHNAR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/run-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": "string",
    "message": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/run-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentId": "string",
      "message": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | string | yes | Unique identifier for the agent. |
| `message` | string | yes | The message or command to send to the agent. |
| `threadId` | string | no | Optional unique identifier for the chat session. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentHistory[]` | array<object> | no | Optional list of prior messages. |
| `hitlDecision` | list | no | Optional human-in-the-loop decision. One of: `approve`, `edit`, `reject`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "additional_metadata": {},
      "request_metadata": {},
      "response": [
        {}
      ],
      "usage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additional_metadata` | object | Additional metadata such as the thread ID. |
| `request_metadata` | object | Response metadata including the request ID. |
| `response` | array<object> | Conversation response blocks returned by the agent run. |
| `usage` | object | Credit usage summary for the run. |

## Native endpoint

Through the native SVAHNAR API, this operation is `POST /v1/agents/run` (base URL `https://api.svahnar.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-agent.md) for the provider-specific parameters and requirements.

