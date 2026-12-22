# VisionFly: Serve CDN Image

Retrieves an image from the VisionFly CDN.

```
POST https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/serve-cdn-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VisionFly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/serve-cdn-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/serve-cdn-image/run', {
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
| `format` | string | no | Output format such as webp, avif, png, jpeg, or auto. |
| `height` | string | no | Optional output height in pixels. |
| `imageId` | string | no | VisionFly image identifier. |
| `optimize` | string | no | Apply smart optimization. |
| `quality` | string | no | Output quality from 1 to 100. |
| `width` | string | no | Optional output width in pixels. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "meta": {},
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Binary image payload returned by the provider as a buffer wrapper. |
| `meta` | object | Execution metadata including HTTP response details. |
| `success` | boolean | Whether the CDN transform request succeeded. |

## Native endpoint

Through the native VisionFly API, this operation is `GET /cdn/:image_id` (base URL `https://api.visionfly.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/serve-cdn-image.md) for the provider-specific parameters and requirements.

