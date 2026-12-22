# Mediastack Universal API Examples

These examples use the MindCloud API key and Mediastack connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search News

Finds news articles in Mediastack.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mediastack/actions/search-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mediastack/actions/search-news/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "author": "string",
      "category": "string",
      "country": "string",
      "description": "string",
      "image": "https://example.com",
      "language": "string",
      "published_at": "2026-05-07T12:00:00.000Z",
      "source": "Ava Chen",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Search News action reference](actions/search-news.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mediastack/latest/actions/search-news).
