# LLMLayer: Scrape Main Content Markdown

Retrieves scraped main website content as markdown from LLMLayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/scrape-main-content-markdown/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LLMLayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/scrape-main-content-markdown/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/scrape-main-content-markdown/run', {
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
| `url` | string | yes | Website URL to scrape. Example: `https://example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cost": 1,
      "html": "string",
      "markdown": "string",
      "metadata": {},
      "pdf": "string",
      "screenshot": "string",
      "statusCode": 1,
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cost` | number | LLMLayer request cost. |
| `html` | string | HTML content extracted from the target page. |
| `markdown` | string | Markdown content extracted from the target page. |
| `metadata` | object | Additional metadata returned by LLMLayer. |
| `pdf` | string | PDF output when requested. |
| `screenshot` | string | Base64 screenshot output when requested. |
| `statusCode` | number | HTTP status code returned by the target page. |
| `title` | string | Resolved page title. |
| `url` | string | Scraped URL. |

## Native endpoint

Through the native LLMLayer API, this operation is `POST /api/v2/scrape` (base URL `https://api.llmlayer.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/scrape-main-content-markdown.md) for the provider-specific parameters and requirements.

