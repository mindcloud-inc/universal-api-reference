# NVIDIA: Create Chat Completion (meta/llama3-8b-instruct)

Creates a chat completion in NVIDIA using meta/llama3-8b-instruct.

```
POST https://connect.mindcloud.co/v2/universal/apps/nVIDIA/actions/create-chat-completion-meta-llama3-8b-instruct/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NVIDIA `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nVIDIA/actions/create-chat-completion-meta-llama3-8b-instruct/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "model": "meta/llama3-8b-instruct",
    "messages[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nVIDIA/actions/create-chat-completion-meta-llama3-8b-instruct/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "model": "meta/llama3-8b-instruct",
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
| `model` | string | yes | Model name to use. Default: `meta/llama3-8b-instruct`. Example: `meta/llama3-8b-instruct`. |
| `messages[]` | array<object> | yes | Conversation messages array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "choices": [
        {}
      ],
      "created": 1,
      "id": "string",
      "model": "string",
      "object": "string",
      "usage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `choices` | array<object> |  |
| `created` | number |  |
| `id` | string |  |
| `model` | string |  |
| `object` | string |  |
| `usage` | object |  |

## Native endpoint

Through the native NVIDIA API, this operation is `POST /v1/chat/completions` (base URL `https://integrate.api.nvidia.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-chat-completion-meta-llama3-8b-instruct.md) for the provider-specific parameters and requirements.

