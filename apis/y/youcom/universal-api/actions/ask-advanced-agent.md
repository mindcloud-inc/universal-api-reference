# You.com: Ask Advanced Agent

Retrieves an advanced agent response from You.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/youcom/actions/ask-advanced-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a You.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youcom/actions/ask-advanced-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/youcom/actions/ask-advanced-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input` | string | yes | Question to answer. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agent": "string",
      "input": [
        [
          {}
        ]
      ],
      "mode": "string",
      "output": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agent` | string | Agent that handled the run. |
| `input[]` | array<object> | Conversation input messages sent to the run. |
| `input[].content` | string | Input message content. |
| `input[].role` | string | Input message role. |
| `mode` | string | Execution mode returned by the API. |
| `output[]` | array<object> | Returned agent output messages. |
| `output[].text` | string | Rendered answer text for the output message. |
| `output[].type` | string | Output message type token. |

## Native endpoint

Through the native You.com API, this operation is `POST /v1/agents/runs` (base URL `https://api.you.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/ask-advanced-agent.md) for the provider-specific parameters and requirements.

