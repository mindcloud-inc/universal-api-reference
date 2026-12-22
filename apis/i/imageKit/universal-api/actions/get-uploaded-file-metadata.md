# ImageKit.io: Get Uploaded File Metadata

Retrieves uploaded file metadata from ImageKit.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/imageKit/actions/get-uploaded-file-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ImageKit.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imageKit/actions/get-uploaded-file-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imageKit/actions/get-uploaded-file-metadata/run', {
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
| `fileId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "density": 1,
      "format": "string",
      "hasColorProfile": true,
      "hasTransparency": true,
      "height": 1,
      "pHash": "string",
      "quality": 1,
      "size": 1,
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `density` | number |  |
| `format` | string |  |
| `hasColorProfile` | boolean |  |
| `hasTransparency` | boolean |  |
| `height` | number |  |
| `pHash` | string |  |
| `quality` | number |  |
| `size` | number |  |
| `width` | number |  |

## Native endpoint

Through the native ImageKit.io API, this operation is `GET /files/:fileId/metadata` (base URL `https://api.imagekit.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-uploaded-file-metadata.md) for the provider-specific parameters and requirements.

