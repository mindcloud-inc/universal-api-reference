# Pinecone: List Models

Retrieves available inference models from Pinecone.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/list-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinecone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/list-models/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | no | Optional model type filter: embed or rerank. Example: `embed`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `vectorType` | string | no | Optional embedding vector type filter: dense or sparse. Example: `dense`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "models": [
        {
          "default_dimension": 1,
          "max_batch_size": 1,
          "max_sequence_length": 1,
          "modality": "string",
          "model": "string",
          "provider_name": "Ava Chen",
          "short_description": "string",
          "supported_dimensions": [
            1
          ],
          "supported_metrics": [
            "string"
          ],
          "supported_parameters": [
            {
              "parameter": "string",
              "required": true,
              "type": "string",
              "value_type": "string"
            }
          ],
          "type": "string",
          "vector_type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `models[].default_dimension` | number |  |
| `models[].max_batch_size` | number |  |
| `models[].max_sequence_length` | number |  |
| `models[].modality` | string |  |
| `models[].model` | string |  |
| `models[].provider_name` | string |  |
| `models[].short_description` | string |  |
| `models[].supported_dimensions[]` | number |  |
| `models[].supported_metrics[]` | string |  |
| `models[].supported_parameters[].parameter` | string |  |
| `models[].supported_parameters[].required` | boolean |  |
| `models[].supported_parameters[].type` | string |  |
| `models[].supported_parameters[].value_type` | string |  |
| `models[].type` | string |  |
| `models[].vector_type` | string |  |

## Native endpoint

Through the native Pinecone API, this operation is `GET /models` (base URL `https://api.pinecone.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-models.md) for the provider-specific parameters and requirements.

