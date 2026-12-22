# Cerebras AI: Retrieve Public Model (OpenRouter)

Retrieves an OpenRouter-formatted public model from Cerebras AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/retrieve-public-model-open-router/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cerebras AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/retrieve-public-model-open-router/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "modelId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/retrieve-public-model-open-router/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "modelId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modelId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contextLength": 1,
      "created": 1,
      "datacenters": [
        {}
      ],
      "description": "string",
      "huggingFaceId": "string",
      "id": "string",
      "inputModalities": [
        "string"
      ],
      "maxOutputLength": 1,
      "name": "Ava Chen",
      "openrouter": {},
      "outputModalities": [
        "string"
      ],
      "pricing": {},
      "quantization": "string",
      "supportedFeatures": [
        "string"
      ],
      "supportedSamplingParameters": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contextLength` | number |  |
| `created` | number |  |
| `datacenters` | array<object> |  |
| `description` | string |  |
| `huggingFaceId` | string |  |
| `id` | string |  |
| `inputModalities` | array<string> |  |
| `maxOutputLength` | number |  |
| `name` | string |  |
| `openrouter` | object |  |
| `outputModalities` | array<string> |  |
| `pricing` | object |  |
| `quantization` | string |  |
| `supportedFeatures` | array<string> |  |
| `supportedSamplingParameters` | array<string> |  |

## Native endpoint

Through the native Cerebras AI API, this operation is `GET /public/v1/models/:modelId` (base URL `https://api.cerebras.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-public-model-open-router.md) for the provider-specific parameters and requirements.

