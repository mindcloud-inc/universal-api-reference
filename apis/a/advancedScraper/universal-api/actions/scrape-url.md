# Advanced Scraper: Scrape URL

Retrieves scraped data from a remote URL in Advanced Scraper.

```
POST https://connect.mindcloud.co/v2/universal/apps/advancedScraper/actions/scrape-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Advanced Scraper `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/advancedScraper/actions/scrape-url/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/advancedScraper/actions/scrape-url/run', {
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
| `url` | string | yes | Remote URL to scrape. |
| `country` | string | no | Optional two-character country code for originating IP address. |
| `render` | boolean | no | Render the remote page with a browser. Set false for images, JSON, PDFs, XML, or other files. |
| `selector` | string | no | CSS selector to return only selected content. |
| `timeout` | number | no | Timeout in seconds before returning a result. APILayer documents min 5 and max 45. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string",
      "options": {},
      "request_headers": {},
      "response_headers": {},
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string | The scraped response body returned by APILayer. |
| `options` | object | Scraping options applied by APILayer for the request. |
| `request_headers` | object | Headers APILayer sent to the remote site. |
| `response_headers` | object | Headers returned by the remote site. |
| `url` | string | The remote URL that was scraped. |

## Native endpoint

Through the native Advanced Scraper API, this operation is `GET /scraper` (base URL `https://api.apilayer.com/adv_scraper`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/scrape-url.md) for the provider-specific parameters and requirements.

