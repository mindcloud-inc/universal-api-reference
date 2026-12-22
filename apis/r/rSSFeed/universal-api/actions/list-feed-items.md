# RSS Feed: List Feed Items

Retrieves items from the configured RSS feed.

```
POST https://connect.mindcloud.co/v2/universal/apps/rSSFeed/actions/list-feed-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RSS Feed `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rSSFeed/actions/list-feed-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rSSFeed/actions/list-feed-items/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "description": "string",
      "guid": "string",
      "link": "https://example.com",
      "pubDate": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string | Author reported by the feed when available. |
| `description` | string | Item description or content snippet from the feed. |
| `guid` | string | Unique identifier for the RSS item. |
| `link` | string | Canonical URL for the RSS item. |
| `pubDate` | string | Publication date reported by the feed. |
| `title` | string | Title of the RSS item. |

## Native endpoint

Through the native RSS Feed API, this operation is `GET {{credentials.feedUrl}}` (base URL `{{credentials.feedUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-feed-items.md) for the provider-specific parameters and requirements.

