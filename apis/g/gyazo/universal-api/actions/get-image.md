# Gyazo: Get Image

Retrieves an image from Gyazo.

```
POST https://connect.mindcloud.co/v2/universal/apps/gyazo/actions/get-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gyazo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gyazo/actions/get-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "imageId": "8980c52421e452ac3355ca3e5cfe7a0c"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gyazo/actions/get-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "imageId": "8980c52421e452ac3355ca3e5cfe7a0c"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `imageId` | string | yes | The Gyazo image ID. Example: `8980c52421e452ac3355ca3e5cfe7a0c`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "image_id": "string",
      "metadata": {},
      "ocr": {},
      "permalink_url": "https://example.com",
      "thumb_url": "https://example.com",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `image_id` | string |  |
| `metadata` | object |  |
| `ocr` | object |  |
| `permalink_url` | string |  |
| `thumb_url` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Gyazo API, this operation is `GET /api/images/:image_id` (base URL `https://api.gyazo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-image.md) for the provider-specific parameters and requirements.

