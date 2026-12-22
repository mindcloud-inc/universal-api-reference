# PDF.co: Upload File from URL

Uploads a file from a URL to PDF.co.

```
POST https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/upload-file-from-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF.co `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/upload-file-from-url/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/upload-file-from-url/run', {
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
| `url` | string | yes | Public URL of the file to upload. |
| `name` | string | no | Optional name for the stored temporary file. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `expiration` | number | no | Optional temporary file expiration in minutes. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "credits": 1,
      "duration": 1,
      "error": true,
      "name": "Ava Chen",
      "outputLinkValidTill": "2026-05-07T12:00:00.000Z",
      "remainingCredits": 1,
      "status": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits` | number | Credits consumed by this call. |
| `duration` | number | Processing duration in ms. |
| `error` | boolean | Whether the request failed. |
| `name` | string | Stored temporary filename. |
| `outputLinkValidTill` | date | Expiration timestamp for the temporary URL. |
| `remainingCredits` | number | Credits left in the account. |
| `status` | number | HTTP-like status code from PDF.co. |
| `url` | string | Temporary PDF.co URL for the uploaded file. |

## Native endpoint

Through the native PDF.co API, this operation is `POST /file/upload/url` (base URL `https://api.pdf.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-file-from-url.md) for the provider-specific parameters and requirements.

