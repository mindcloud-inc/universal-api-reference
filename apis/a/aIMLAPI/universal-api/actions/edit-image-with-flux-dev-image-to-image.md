# AI/ML API: Edit Image With Flux Dev Image To Image

Creates an edited image with Flux Dev in AI/ML API.

```
POST https://connect.mindcloud.co/v2/universal/apps/aIMLAPI/actions/edit-image-with-flux-dev-image-to-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AI/ML API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aIMLAPI/actions/edit-image-with-flux-dev-image-to-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "imageUrl": "https://example.com",
    "prompt": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aIMLAPI/actions/edit-image-with-flux-dev-image-to-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "imageUrl": "https://example.com",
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
| `imageUrl` | string | yes | The URL of the reference image. |
| `prompt` | string | yes | The text prompt describing how the image should be edited. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `guidanceScale` | number | no |  |
| `numImages` | number | no | Default: `1`. |
| `strength` | number | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AI/ML API API returns.

## Native endpoint

Through the native AI/ML API API, this operation is `POST /v1/images/generations` (base URL `https://api.aimlapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/edit-image-with-flux-dev-image-to-image.md) for the provider-specific parameters and requirements.

