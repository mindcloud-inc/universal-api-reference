# xAI: Get Image Generation Model

Retrieves an image generation model from the xAI API.

```
POST https://connect.mindcloud.co/v2/universal/apps/xAI/actions/get-image-generation-model/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a xAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xAI/actions/get-image-generation-model/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xAI/actions/get-image-generation-model/run', {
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
| `model_id` | string | no | ID of the image generation model to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "max_prompt_length": 1,
      "object": "string",
      "owned_by": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `max_prompt_length` | number |  |
| `object` | string |  |
| `owned_by` | string |  |

## Native endpoint

Through the native xAI API, this operation is `GET /image-generation-models/:model_id` (base URL `https://api.x.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-image-generation-model.md) for the provider-specific parameters and requirements.

