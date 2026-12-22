# VisionFly: Delete Image from CDN

Deletes an image from the VisionFly CDN.

```
POST https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/delete-image-from-cdn/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VisionFly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/delete-image-from-cdn/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "imageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/delete-image-from-cdn/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "imageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `imageId` | string | yes | VisionFly image identifier to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "imageId": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `imageId` | string | Deleted image identifier. |
| `success` | boolean | Whether the delete operation succeeded. |

## Native endpoint

Through the native VisionFly API, this operation is `DELETE /cdn/:image_id` (base URL `https://api.visionfly.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-image-from-cdn.md) for the provider-specific parameters and requirements.

