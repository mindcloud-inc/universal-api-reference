# Reka Vision: Get Reel (V1)

Retrieves a reel generation status from Reka Vision.

```
POST https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/get-reel-v1/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reka Vision `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/get-reel-v1/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/get-reel-v1/run', {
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
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "generationConfig": "string",
      "id": "string",
      "output": [
        {}
      ],
      "prompt": "string",
      "renderingConfig": "string",
      "status": "string",
      "updatedAt": "string",
      "videoUrls": [
        "https://example.com"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | Creation timestamp |
| `generationConfig` | string | Generation configuration used |
| `id` | string | Unique identifier for the generation |
| `output` | array<object> | Generated reel outputs |
| `prompt` | string | Prompt used for generation |
| `renderingConfig` | string | Rendering configuration used |
| `status` | string | Current status of the generation |
| `updatedAt` | string | Last update timestamp |
| `videoUrls` | array<string> | List of input video URLs |

## Native endpoint

Through the native Reka Vision API, this operation is `GET /v1/clips/:id` (base URL `https://vision-agent.api.reka.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-reel-v1.md) for the provider-specific parameters and requirements.

