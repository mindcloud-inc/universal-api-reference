# Quick Scraper: Parse URL

Retrieves scraped page content from Quick Scraper.

```
POST https://connect.mindcloud.co/v2/universal/apps/quickScraper/actions/parse-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quick Scraper `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickScraper/actions/parse-url/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickScraper/actions/parse-url/run', {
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
| `url` | string | yes | The public page URL Quick Scraper should fetch and return. Default: `https://example.com`. Example: `https://example.com`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Quick Scraper API returns.

## Native endpoint

Through the native Quick Scraper API, this operation is `GET /parse` (base URL `https://api.quickscraper.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/parse-url.md) for the provider-specific parameters and requirements.

