# Anthropic: Count Message Tokens

Counts tokens in an Anthropic message request.

```
POST https://connect.mindcloud.co/v2/universal/apps/anthropic/actions/count-message-tokens/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Anthropic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anthropic/actions/count-message-tokens/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "model": "claude-sonnet-4-5-20250929",
    "messages[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anthropic/actions/count-message-tokens/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "model": "claude-sonnet-4-5-20250929",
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
| `model` | string | yes | The model that would complete your prompt. Example: `claude-sonnet-4-5-20250929`. |
| `messages[]` | array<object> | yes | Input conversation messages. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `system` | string | no | System prompt content. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "inputTokens": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `inputTokens` | number |  |

## Native endpoint

Through the native Anthropic API, this operation is `POST /v1/messages/count_tokens` (base URL `https://api.anthropic.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-message-tokens.md) for the provider-specific parameters and requirements.

