# Fluents: Get Voice

Retrieves a voice from your Fluents account.

```
POST https://connect.mindcloud.co/v2/universal/apps/fluents/actions/get-voice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fluents `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fluents/actions/get-voice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fluents/actions/get-voice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Fluents voice ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "api_key": "string",
      "description": "string",
      "experimental_input_streaming": true,
      "id": "string",
      "label": "string",
      "model_id": "string",
      "optimize_streaming_latency": 1,
      "similarity_boost": 1,
      "stability": 1,
      "type": "string",
      "user_id": "string",
      "voice_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_key` | string |  |
| `description` | string |  |
| `experimental_input_streaming` | boolean |  |
| `id` | string |  |
| `label` | string |  |
| `model_id` | string |  |
| `optimize_streaming_latency` | number |  |
| `similarity_boost` | number |  |
| `stability` | number |  |
| `type` | string |  |
| `user_id` | string |  |
| `voice_id` | string |  |

## Native endpoint

Through the native Fluents API, this operation is `GET /voices` (base URL `https://api.fluents.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-voice.md) for the provider-specific parameters and requirements.

