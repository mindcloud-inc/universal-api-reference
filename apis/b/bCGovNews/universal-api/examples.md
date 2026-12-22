# BC Gov News Universal API Examples

These examples use the MindCloud API key and BC Gov News connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Agriculture and Food News

Retrieves Agriculture and Food announcements from BC Gov News.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bCGovNews/actions/list-agriculture-and-food-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bCGovNews/actions/list-agriculture-and-food-news/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "category": "string",
      "description": "string",
      "guid": "string",
      "link": "https://example.com",
      "pubDate": "2026-05-07T12:00:00.000Z",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Agriculture and Food News action reference](actions/list-agriculture-and-food-news.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bCGovNews/latest/actions/list-agriculture-and-food-news).
