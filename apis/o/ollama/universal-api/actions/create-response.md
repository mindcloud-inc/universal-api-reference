# Ollama: Create Response

Creates an OpenAI-compatible response in Ollama.

```
POST https://connect.mindcloud.co/v2/universal/apps/ollama/actions/create-response/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ollama `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ollama/actions/create-response/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "model": "string",
    "input": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ollama/actions/create-response/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "model": "string",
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
| `model` | string | yes |  |
| `input` | string | yes |  |
| `instructions` | string | no |  |
| `tools[]` | array<object> | no |  |
| `stream` | boolean | no |  |
| `temperature` | number | no |  |
| `topP` | number | no |  |
| `maxOutputTokens` | number | no |  |
| `truncation` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "id": "string",
      "model": "string",
      "object": "string",
      "output": [
        {}
      ],
      "status": "string",
      "usage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number |  |
| `id` | string |  |
| `model` | string |  |
| `object` | string |  |
| `output` | array<object> |  |
| `status` | string |  |
| `usage` | object |  |

## Native endpoint

Through the native Ollama API, this operation is `POST /v1/responses` (base URL `https://ollama.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-response.md) for the provider-specific parameters and requirements.

