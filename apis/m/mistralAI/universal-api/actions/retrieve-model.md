# Mistral AI: Retrieve Model

Retrieves model details from Mistral AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/mistralAI/actions/retrieve-model/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mistral AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mistralAI/actions/retrieve-model/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mistralAI/actions/retrieve-model/run', {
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
| `modelId` | string | yes | The ID of the model to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aliases": [
        "string"
      ],
      "capabilities": {},
      "created": 1,
      "default_model_temperature": 1,
      "deprecation": "string",
      "deprecation_replacement_model": "string",
      "description": "string",
      "id": "string",
      "max_context_length": 1,
      "name": "Ava Chen",
      "object": "string",
      "owned_by": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aliases` | array<string> |  |
| `capabilities` | object |  |
| `created` | number |  |
| `default_model_temperature` | number |  |
| `deprecation` | string |  |
| `deprecation_replacement_model` | string |  |
| `description` | string |  |
| `id` | string |  |
| `max_context_length` | number |  |
| `name` | string |  |
| `object` | string |  |
| `owned_by` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Mistral AI API, this operation is `GET /v1/models/:model_id` (base URL `https://api.mistral.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-model.md) for the provider-specific parameters and requirements.

