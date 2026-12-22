# PagePixels: Capture Screenshot



```
POST https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/capture-screenshot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PagePixels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/capture-screenshot/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/capture-screenshot/run', {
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
| `url` | string | yes | The web page URL to capture. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ai": {},
      "directLink": "https://example.com",
      "directThumbnailLink": "https://example.com",
      "embedUrl": "https://example.com",
      "id": "string",
      "isBrowserExtensionScreenshot": true,
      "jobId": "string",
      "screenshotConfigurationId": "string",
      "takenAt": "string",
      "takenAtTimestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ai` | object | The nested AI analysis metadata returned with the screenshot. |
| `directLink` | string | The direct CDN URL for the generated screenshot image. |
| `directThumbnailLink` | string | The direct CDN URL for the generated screenshot thumbnail. |
| `embedUrl` | string | The embed URL for the screenshot or screenshot configuration. |
| `id` | string | The screenshot record ID returned by PagePixels. |
| `isBrowserExtensionScreenshot` | boolean | Whether the screenshot came from the browser extension flow. |
| `jobId` | string | The background job ID when PagePixels associates one with the screenshot. |
| `screenshotConfigurationId` | string | The screenshot configuration ID associated with the captured screenshot. |
| `takenAt` | string | The ISO-like timestamp for when the screenshot was captured. |
| `takenAtTimestamp` | string | The capture timestamp value returned by PagePixels. |

## Native endpoint

Through the native PagePixels API, this operation is `GET /snap` (base URL `https://api.pagepixels.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/capture-screenshot.md) for the provider-specific parameters and requirements.

