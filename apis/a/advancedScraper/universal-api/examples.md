# Advanced Scraper Universal API Examples

These examples use the MindCloud API key and Advanced Scraper connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Scrape URL

Retrieves scraped data from a remote URL in Advanced Scraper.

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

Example response:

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

See the full [Scrape URL action reference](actions/scrape-url.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/advancedScraper/latest/actions/scrape-url).
