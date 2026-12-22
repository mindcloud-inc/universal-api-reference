# ProxyAPI: Create Chat Completion

Creates a chat completion in ProxyAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/proxyAPI/actions/create-chat-completion/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProxyAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proxyAPI/actions/create-chat-completion/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "model": "openrouter/openrouter/free",
    "messages[0].content": "Say hello in five words."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/proxyAPI/actions/create-chat-completion/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "model": "openrouter/openrouter/free",
      "messages[0].content": "Say hello in five words."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `model` | string | yes | OpenAI-compatible model id to run through ProxyAPI. Default: `openrouter/openrouter/free`. Example: `openrouter/openrouter/free`. |
| `messages[0].content` | string | yes | Prompt text for the chat completion. Example: `Say hello in five words.`. |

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
      "provider": "string",
      "usage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `choices` | array<object> | Generated completion choices. |
| `created` | number | Unix timestamp when the completion was created. |
| `id` | string | Chat completion id. |
| `model` | string | Model used for the completion. |
| `object` | string | Returned object type. |
| `provider` | string | Provider that served the request through ProxyAPI. |
| `usage` | object | Token usage and cost metadata. |

## Native endpoint

Through the native ProxyAPI API, this operation is `POST /chat/completions` (base URL `https://openai.api.proxyapi.ru/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-chat-completion.md) for the provider-specific parameters and requirements.

