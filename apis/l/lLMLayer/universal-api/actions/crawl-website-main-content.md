# LLMLayer: Crawl Website Main Content

Streams crawled main website content from LLMLayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/crawl-website-main-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LLMLayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/crawl-website-main-content/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/crawl-website-main-content/run', {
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
| `url` | string | yes | Website URL to crawl. Example: `https://example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "stream": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `stream` | string | Server-sent crawl stream output. |

## Native endpoint

Through the native LLMLayer API, this operation is `POST /api/v2/crawl_stream` (base URL `https://api.llmlayer.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/crawl-website-main-content.md) for the provider-specific parameters and requirements.

