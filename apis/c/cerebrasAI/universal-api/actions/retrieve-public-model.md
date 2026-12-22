# Cerebras AI: Retrieve Public Model

Retrieves a public model from Cerebras AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/retrieve-public-model/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cerebras AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/retrieve-public-model/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cerebrasAI/actions/retrieve-public-model/run', {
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
      "architecture": {},
      "capabilities": {},
      "created": 1,
      "datacenterLocations": [
        {}
      ],
      "deprecated": true,
      "description": "string",
      "huggingFaceId": "string",
      "id": "string",
      "limits": {},
      "name": "Ava Chen",
      "object": "string",
      "ownedBy": "string",
      "preview": true,
      "pricing": {},
      "quantization": "string",
      "supportedParameters": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `architecture` | object |  |
| `capabilities` | object |  |
| `created` | number |  |
| `datacenterLocations` | array<object> |  |
| `deprecated` | boolean |  |
| `description` | string |  |
| `huggingFaceId` | string |  |
| `id` | string |  |
| `limits` | object |  |
| `name` | string |  |
| `object` | string |  |
| `ownedBy` | string |  |
| `preview` | boolean |  |
| `pricing` | object |  |
| `quantization` | string |  |
| `supportedParameters` | object |  |

## Native endpoint

Through the native Cerebras AI API, this operation is `GET /public/v1/models/:modelId` (base URL `https://api.cerebras.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-public-model.md) for the provider-specific parameters and requirements.

