# SCRNIFY.com: Capture Screenshot or Video

Captures a screenshot or video with SCRNIFY.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/sCRNIFYcom/actions/capture-screenshot-or-video/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SCRNIFY.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sCRNIFYcom/actions/capture-screenshot-or-video/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com",
    "format": "0",
    "type": "0",
    "width": "1280"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sCRNIFYcom/actions/capture-screenshot-or-video/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com",
      "format": "0",
      "type": "0",
      "width": "1280"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | URL of the page to capture. Example: `https://example.com`. |
| `format` | list | yes | Output format. One of: `0`, `1`, `2`, `3`, `4`. |
| `type` | list | yes | Capture type. One of: `0`, `1`. |
| `width` | number | yes | Viewport width in pixels. Example: `1280`. |
| `height` | number | no | Viewport height in pixels. Example: `720`. |
| `fullPage` | boolean | no | Capture the full page. Default: `false`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SCRNIFY.com API returns.

## Native endpoint

Through the native SCRNIFY.com API, this operation is `GET /capture` (base URL `https://api.scrnify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/capture-screenshot-or-video.md) for the provider-specific parameters and requirements.

