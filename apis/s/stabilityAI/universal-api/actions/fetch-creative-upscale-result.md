# Stability AI: Fetch Creative Upscale Result

Retrieves a creative upscale result from Stability AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/stabilityAI/actions/fetch-creative-upscale-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stability AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stabilityAI/actions/fetch-creative-upscale-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "creative-upscale-result-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stabilityAI/actions/fetch-creative-upscale-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "creative-upscale-result-id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Creative Upscale result id returned by Stability AI. Example: `creative-upscale-result-id`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "finish_reason": "string",
      "id": "string",
      "image": "string",
      "seed": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `finish_reason` | string | Reason the generation finished when available. |
| `id` | string | Asynchronous generation result identifier when the job is still in progress. |
| `image` | string | Generated image encoded as base64 when the job is complete. |
| `seed` | number | Seed used for the generation when available. |
| `status` | string | Asynchronous generation status when the job is still in progress. |

## Native endpoint

Through the native Stability AI API, this operation is `GET /v2beta/stable-image/upscale/creative/result/[:id]` (base URL `https://api.stability.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-creative-upscale-result.md) for the provider-specific parameters and requirements.

