# Browserless: Unblock Url

Retrieves page content from blocked sites in Browserless.

```
POST https://connect.mindcloud.co/v2/universal/apps/browserless/actions/unblock-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Browserless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserless/actions/unblock-url/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserless/actions/unblock-url/run', {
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
| `url` | string | yes | The URL of the site to unblock. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `content` | boolean | no | Whether to return HTML content in the unblock response. |
| `cookies` | boolean | no | Whether to return cookies in the unblock response. |
| `screenshot` | boolean | no | Whether to return a full-page screenshot in the unblock response. |
| `browserWSEndpoint` | boolean | no | Whether to keep the browser alive and return a browserWSEndpoint for reconnects. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "browserWSEndpoint": "string",
      "content": "string",
      "screenshot": "string",
      "ttl": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `browserWSEndpoint` | string | Reconnect endpoint returned when Browserless keeps the browser session alive. |
| `content` | string | HTML content returned by Browserless when content capture is enabled. |
| `screenshot` | string | Base64 screenshot returned when screenshot capture is enabled. |
| `ttl` | number | Browser session time-to-live reported by Browserless. |

## Native endpoint

Through the native Browserless API, this operation is `POST /unblock` (base URL `https://production-sfo.browserless.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/unblock-url.md) for the provider-specific parameters and requirements.

