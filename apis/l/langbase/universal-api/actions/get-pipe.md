# Langbase: Get Pipe



```
POST https://connect.mindcloud.co/v2/universal/apps/langbase/actions/get-pipe/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Langbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/langbase/actions/get-pipe/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ownerLogin": "string",
    "pipeName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/langbase/actions/get-pipe/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ownerLogin": "string",
      "pipeName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ownerLogin` | string | yes | Owner login that owns the pipe. |
| `pipeName` | string | yes | Pipe name to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "frequencyPenalty": 1,
      "json": true,
      "maxTokens": 1,
      "memory": [
        {}
      ],
      "messages": [
        {}
      ],
      "model": "string",
      "moderate": true,
      "name": "Ava Chen",
      "ownerLogin": "string",
      "parallelToolCalls": true,
      "presencePenalty": 1,
      "status": "string",
      "stop": [
        "string"
      ],
      "store": true,
      "stream": true,
      "temperature": 1,
      "toolChoice": "string",
      "tools": [
        {}
      ],
      "topP": 1,
      "variables": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `frequencyPenalty` | number |  |
| `json` | boolean |  |
| `maxTokens` | number |  |
| `memory` | array<object> |  |
| `messages` | array<object> |  |
| `model` | string |  |
| `moderate` | boolean |  |
| `name` | string |  |
| `ownerLogin` | string |  |
| `parallelToolCalls` | boolean |  |
| `presencePenalty` | number |  |
| `status` | string |  |
| `stop` | array<string> |  |
| `store` | boolean |  |
| `stream` | boolean |  |
| `temperature` | number |  |
| `toolChoice` | string |  |
| `tools` | array<object> |  |
| `topP` | number |  |
| `variables` | array<object> |  |

## Native endpoint

Through the native Langbase API, this operation is `GET v1/pipes/:ownerLogin/:pipeName` (base URL `https://api.langbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pipe.md) for the provider-specific parameters and requirements.

