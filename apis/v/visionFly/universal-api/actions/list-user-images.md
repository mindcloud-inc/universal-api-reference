# VisionFly: List User Images

Retrieves user images from the VisionFly CDN.

```
POST https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/list-user-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VisionFly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/list-user-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/list-user-images/run', {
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
| `cursor` | string | no | Pagination cursor from a previous response. |
| `limit` | string | no | Maximum number of images to return. |
| `project` | string | no | Optional project slug filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "images": [
        {}
      ],
      "nextCursor": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `images` | array<object> | Images matching the request. |
| `nextCursor` | string | Cursor for the next page, if any. |
| `total` | number | Total number of returned images. |

## Native endpoint

Through the native VisionFly API, this operation is `GET /cdn/images` (base URL `https://api.visionfly.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-images.md) for the provider-specific parameters and requirements.

