# World News API Universal API Examples

These examples use the MindCloud API key and World News API connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search News

Finds news articles in World News API by filter criteria.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/search-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/search-news/run', {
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
      "available": 1,
      "news": [
        {}
      ],
      "number": 1,
      "offset": 1
    }
  ],
  "meta": {}
}
```

See the full [Search News action reference](actions/search-news.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/worldNewsAPI/latest/actions/search-news).

## Suggest News Source

Creates a news source suggestion in World News API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/suggest-news-source/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://www.cnn.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/suggest-news-source/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://www.cnn.com"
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
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Suggest News Source action reference](actions/suggest-news-source.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/worldNewsAPI/latest/actions/suggest-news-source).
