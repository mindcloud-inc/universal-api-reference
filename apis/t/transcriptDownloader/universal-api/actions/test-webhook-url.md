# Transcript Downloader: Test Webhook URL

Tests a webhook URL in Transcript Downloader.

```
POST https://connect.mindcloud.co/v2/universal/apps/transcriptDownloader/actions/test-webhook-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transcript Downloader `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transcriptDownloader/actions/test-webhook-url/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transcriptDownloader/actions/test-webhook-url/run', {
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
| `url` | string | yes | The webhook URL to test. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "httpStatus": 1,
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `httpStatus` | number |  |
| `message` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Transcript Downloader API, this operation is `POST /api/webhook/test` (base URL `https://dashboard.transcriptdownloader.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/test-webhook-url.md) for the provider-specific parameters and requirements.

