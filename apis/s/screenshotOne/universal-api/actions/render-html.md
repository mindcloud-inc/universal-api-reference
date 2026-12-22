# ScreenshotOne: Render HTML



```
POST https://connect.mindcloud.co/v2/universal/apps/screenshotOne/actions/render-html/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScreenshotOne `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/screenshotOne/actions/render-html/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "html": "<html><body>Hello</body></html>"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/screenshotOne/actions/render-html/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "html": "<html><body>Hello</body></html>"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `html` | string | yes | Example: `<html><body>Hello</body></html>`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cacheUrl": "https://example.com",
      "metadata": {
        "imageSize": {
          "height": "string",
          "width": "string"
        },
        "pageTitle": "string"
      },
      "screenshotUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cacheUrl` | string |  |
| `metadata.imageSize.height` | string |  |
| `metadata.imageSize.width` | string |  |
| `metadata.pageTitle` | string |  |
| `screenshotUrl` | string |  |

## Native endpoint

Through the native ScreenshotOne API, this operation is `GET /take` (base URL `https://api.screenshotone.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/render-html.md) for the provider-specific parameters and requirements.

