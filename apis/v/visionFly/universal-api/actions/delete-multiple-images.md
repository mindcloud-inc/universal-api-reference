# VisionFly: Delete Multiple Images

Deletes multiple images from the VisionFly CDN.

```
POST https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/delete-multiple-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VisionFly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/delete-multiple-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "imageIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/delete-multiple-images/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "imageIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `imageIds[]` | array<string> | yes | Array of VisionFly image identifiers to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": 1,
      "failed": 1,
      "results": [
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
| `deleted` | number | Number of deleted images. |
| `failed` | number | Number of images that failed to delete. |
| `results` | array<object> | Per-image delete results. |

## Native endpoint

Through the native VisionFly API, this operation is `DELETE /cdn/images` (base URL `https://api.visionfly.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-multiple-images.md) for the provider-specific parameters and requirements.

