# Ollama: Create Anthropic Message

Creates an Anthropic-compatible message in Ollama.

```
POST https://connect.mindcloud.co/v2/universal/apps/ollama/actions/create-anthropic-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ollama `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ollama/actions/create-anthropic-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "model": "string",
    "maxTokens": 1,
    "messages[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ollama/actions/create-anthropic-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "model": "string",
      "maxTokens": 1,
      "messages[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `model` | string | yes |  |
| `maxTokens` | number | yes |  |
| `messages[]` | array<object> | yes | Array of message objects. |
| `system` | string | no |  |
| `stream` | boolean | no |  |
| `temperature` | number | no |  |
| `topP` | number | no |  |
| `topK` | number | no |  |
| `stopSequences[]` | array<string> | no |  |
| `tools[]` | array<object> | no |  |
| `thinking` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": [
        {}
      ],
      "id": "string",
      "model": "string",
      "role": "string",
      "stopReason": "string",
      "type": "string",
      "usage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | array<object> |  |
| `id` | string |  |
| `model` | string |  |
| `role` | string |  |
| `stopReason` | string |  |
| `type` | string |  |
| `usage` | object |  |

## Native endpoint

Through the native Ollama API, this operation is `POST /v1/messages` (base URL `https://ollama.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-anthropic-message.md) for the provider-specific parameters and requirements.

