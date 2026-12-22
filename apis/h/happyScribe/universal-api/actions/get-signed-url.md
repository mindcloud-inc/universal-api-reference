# HappyScribe: Get Signed URL

Retrieves a signed upload URL from HappyScribe.

```
POST https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/get-signed-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HappyScribe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/get-signed-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filename": "my_media.mp3"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/get-signed-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filename": "my_media.mp3"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filename` | string | yes | Filename and extension of the media file to upload, for example my_media.mp3. Example: `my_media.mp3`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "signedUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `signedUrl` | string | Pre-signed S3 URL to upload the media file to HappyScribe storage. |

## Native endpoint

Through the native HappyScribe API, this operation is `GET /uploads/new` (base URL `https://www.happyscribe.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-signed-url.md) for the provider-specific parameters and requirements.

