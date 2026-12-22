# ScrapFly: Capture Screenshot

Retrieves a webpage screenshot from ScrapFly.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapFly/actions/capture-screenshot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapFly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapFly/actions/capture-screenshot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://web-scraping.dev/product/1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapFly/actions/capture-screenshot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://web-scraping.dev/product/1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `capture` | string | no | Area to capture: viewport, full page, or a CSS selector/XPath target. Example: `fullpage`. |
| `format` | string | no | Image format for the returned screenshot, such as jpeg or png. Example: `jpeg`. |
| `resolution` | string | no | Screen resolution in WIDTHxHEIGHT format. Example: `1920x1080`. |
| `url` | string | yes | Target URL to capture as a screenshot. Example: `https://web-scraping.dev/product/1`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ScrapFly API returns.

## Native endpoint

Through the native ScrapFly API, this operation is `GET /screenshot` (base URL `https://api.scrapfly.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/capture-screenshot.md) for the provider-specific parameters and requirements.

