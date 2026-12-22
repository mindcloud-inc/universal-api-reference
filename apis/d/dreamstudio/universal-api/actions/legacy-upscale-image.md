# Dreamstudio: Legacy Upscale Image

Creates a legacy upscale job in Dreamstudio.

```
POST https://connect.mindcloud.co/v2/universal/apps/dreamstudio/actions/legacy-upscale-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dreamstudio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dreamstudio/actions/legacy-upscale-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "image": "string",
    "prompt": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dreamstudio/actions/legacy-upscale-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "image": "string",
      "prompt": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `image` | file | yes | Source image file to upscale. |
| `prompt` | string | yes | Prompt used to guide the upscale. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Async upscale job id. |

## Native endpoint

Through the native Dreamstudio API, this operation is `POST /v2alpha/generation/stable-image/upscale` (base URL `https://api.stability.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/legacy-upscale-image.md) for the provider-specific parameters and requirements.

