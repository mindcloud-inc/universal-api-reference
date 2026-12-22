# Ayrshare: Verify Media URL

Verifies a media URL in Ayrshare.

```
POST https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/verify-media-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ayrshare `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/verify-media-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/verify-media-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | HTTPS media URL to verify. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "contentType": "string",
      "height": 1,
      "message": "string",
      "status": "string",
      "urlExists": true,
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | Ayrshare error code. |
| `contentType` | string | Detected content type. |
| `height` | number | Image height when returned. |
| `message` | string | Verification or error message. |
| `status` | string | Verification status. |
| `urlExists` | boolean | Whether the media URL exists. |
| `width` | number | Image width when returned. |

## Native endpoint

Through the native Ayrshare API, this operation is `POST /media/urlExists` (base URL `https://api.ayrshare.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-media-url.md) for the provider-specific parameters and requirements.

