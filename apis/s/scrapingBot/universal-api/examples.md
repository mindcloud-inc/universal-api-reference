# ScrapingBot Universal API Examples

These examples use the MindCloud API key and ScrapingBot connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Google Search



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingBot/actions/google-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "best web scraping tools 2025"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingBot/actions/google-search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "best web scraping tools 2025"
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
      "creditsUsed": 1,
      "duration": "string",
      "organic": [
        {}
      ],
      "peopleAlsoAsk": [
        {}
      ],
      "relatedSearches": [
        {}
      ],
      "searchParameters": {},
      "statusCode": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Google Search action reference](actions/google-search.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/scrapingBot/latest/actions/google-search).
