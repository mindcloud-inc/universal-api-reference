# Pinecone: Describe Model

Retrieves details for a Pinecone model.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/describe-model/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinecone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/describe-model/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "modelName": "multilingual-e5-large"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/describe-model/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "modelName": "multilingual-e5-large"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modelName` | string | yes | The name of the model to describe. Example: `multilingual-e5-large`. |

## Response

```json
{
  "success": true,
  "data": [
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
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `default_dimension` | number |  |
| `max_batch_size` | number |  |
| `max_sequence_length` | number |  |
| `modality` | string |  |
| `model` | string |  |
| `provider_name` | string |  |
| `short_description` | string |  |
| `supported_dimensions[]` | number |  |
| `supported_metrics[]` | string |  |
| `supported_parameters[].parameter` | string |  |
| `supported_parameters[].required` | boolean |  |
| `supported_parameters[].type` | string |  |
| `supported_parameters[].value_type` | string |  |
| `type` | string |  |
| `vector_type` | string |  |

## Native endpoint

Through the native Pinecone API, this operation is `GET /models/:model_name` (base URL `https://api.pinecone.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/describe-model.md) for the provider-specific parameters and requirements.

