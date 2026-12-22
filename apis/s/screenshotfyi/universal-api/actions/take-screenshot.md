# screenshot.fyi: Take Screenshot



```
POST https://connect.mindcloud.co/v2/universal/apps/screenshotfyi/actions/take-screenshot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a screenshot.fyi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/screenshotfyi/actions/take-screenshot/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/screenshotfyi/actions/take-screenshot/run', {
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
| `url` | string | yes | The public webpage URL to capture. Example: `https://example.com`. |
| `width` | number | no | Optional viewport width in pixels. Example: `1440`. |
| `height` | number | no | Optional viewport height in pixels. Example: `900`. |
| `format` | string | no | Optional image format override. Example: `jpg`. |
| `fullPage` | boolean | no | Capture the full page instead of the default viewport. Example: `true`. |
| `darkMode` | boolean | no | Render the screenshot in dark mode when supported. Example: `false`. |
| `disableCookieBanners` | boolean | no | Remove cookie banners and similar overlays when possible. Example: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `url` | string | URL of the generated screenshot asset returned by screenshot.fyi. |

## Native endpoint

Through the native screenshot.fyi API, this operation is `GET /take` (base URL `https://screenshot.fyi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/take-screenshot.md) for the provider-specific parameters and requirements.

