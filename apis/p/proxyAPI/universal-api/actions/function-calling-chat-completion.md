# ProxyAPI: Function-Calling Chat Completion

Creates a function-calling chat completion in ProxyAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/proxyAPI/actions/function-calling-chat-completion/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProxyAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proxyAPI/actions/function-calling-chat-completion/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "model": "openrouter/openrouter/free",
    "messages[0].content": "Use the weather tool for Sao Paulo and return only the tool call."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/proxyAPI/actions/function-calling-chat-completion/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "model": "openrouter/openrouter/free",
      "messages[0].content": "Use the weather tool for Sao Paulo and return only the tool call."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `model` | string | yes | Model id to run through ProxyAPI. Default: `openrouter/openrouter/free`. Example: `openrouter/openrouter/free`. |
| `messages[0].content` | string | yes | Prompt that should trigger the function tool call. Default: `Use the weather tool for Sao Paulo and return only the tool call.`. Example: `Use the weather tool for Sao Paulo and return only the tool call.`. |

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
| `choices` | array<object> |  |
| `created` | number |  |
| `id` | string |  |
| `model` | string |  |
| `object` | string |  |
| `provider` | string |  |
| `usage` | object |  |

## Native endpoint

Through the native ProxyAPI API, this operation is `POST /chat/completions` (base URL `https://openai.api.proxyapi.ru/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/function-calling-chat-completion.md) for the provider-specific parameters and requirements.

