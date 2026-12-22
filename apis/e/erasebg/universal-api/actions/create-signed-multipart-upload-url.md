# Erase.bg: Create Signed Multipart Upload URL

Creates a signed multipart upload URL in Erase.bg.

```
POST https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/create-signed-multipart-upload-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Erase.bg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/create-signed-multipart-upload-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/create-signed-multipart-upload-url/run', {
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
| `expiry` | number | no | Expiry time in seconds for the presigned URL. |
| `format` | string | no | File format or extension. |
| `name` | string | no | Desired asset name. |
| `path` | string | no | Destination folder path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "presignedUrl": {
        "fields": {},
        "url": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `presignedUrl` | object |  |
| `presignedUrl.fields` | object |  |
| `presignedUrl.url` | string |  |

## Native endpoint

Through the native Erase.bg API, this operation is `POST /service/platform/assets/v2.0/upload/signed-url` (base URL `https://api.pixelbin.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-signed-multipart-upload-url.md) for the provider-specific parameters and requirements.

