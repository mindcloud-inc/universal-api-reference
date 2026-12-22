# Picnie: Compress Image

Creates a compressed image in Picnie.

```
POST https://connect.mindcloud.co/v2/universal/apps/picnie/actions/compress-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Picnie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/picnie/actions/compress-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1,
    "imageUrl": "https://example.com",
    "imageQuality": "65",
    "imageOutputFormat": "original"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/picnie/actions/compress-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1,
      "imageUrl": "https://example.com",
      "imageQuality": "65",
      "imageOutputFormat": "original"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | Project ID that will own the compressed image. |
| `imageUrl` | string | yes | Image URL to compress. |
| `imageQuality` | number | yes | Compression quality between 55 and 70. Example: `65`. |
| `imageOutputFormat` | string | yes | Output format. Use original, jpg, png, or webp. Default: `original`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": true,
      "message": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | boolean |  |
| `message` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Picnie API, this operation is `POST /compress-image` (base URL `https://picnie.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/compress-image.md) for the provider-specific parameters and requirements.

