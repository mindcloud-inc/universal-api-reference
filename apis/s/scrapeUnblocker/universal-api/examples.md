# ScrapeUnblocker Universal API Examples

These examples use the MindCloud API key and ScrapeUnblocker connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Page Source

Retrieves page source from ScrapeUnblocker.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeUnblocker/actions/get-page-source/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeUnblocker/actions/get-page-source/run', {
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
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Page Source action reference](actions/get-page-source.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/scrapeUnblocker/latest/actions/get-page-source).
