# Ollama: Show Model Details

Retrieves model details from Ollama.

```
POST https://connect.mindcloud.co/v2/universal/apps/ollama/actions/show-model-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ollama `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ollama/actions/show-model-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "model": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ollama/actions/show-model-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "model": "string"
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
| `verbose` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "capabilities": [
        "string"
      ],
      "details": {},
      "license": "string",
      "modelInfo": {},
      "modifiedAt": "string",
      "parameters": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `capabilities` | array<string> |  |
| `details` | object |  |
| `license` | string |  |
| `modelInfo` | object |  |
| `modifiedAt` | string |  |
| `parameters` | string |  |

## Native endpoint

Through the native Ollama API, this operation is `POST /api/show` (base URL `https://ollama.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/show-model-details.md) for the provider-specific parameters and requirements.

