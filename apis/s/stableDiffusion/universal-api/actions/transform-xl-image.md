# Stable Diffusion: Transform XL Image

Transforms an XL image in Stable Diffusion.

```
POST https://connect.mindcloud.co/v2/universal/apps/stableDiffusion/actions/transform-xl-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stable Diffusion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stableDiffusion/actions/transform-xl-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "init_image": "string",
    "text_prompt": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stableDiffusion/actions/transform-xl-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "init_image": "string",
      "text_prompt": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `init_image` | string | yes | Source image to transform. |
| `text_prompt` | string | yes | Primary text prompt for the transformed image. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "artifacts": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `artifacts` | array<object> |  |

## Native endpoint

Through the native Stable Diffusion API, this operation is `POST /v1/generation/stable-diffusion-xl-1024-v1-0/image-to-image` (base URL `https://api.stability.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/transform-xl-image.md) for the provider-specific parameters and requirements.

