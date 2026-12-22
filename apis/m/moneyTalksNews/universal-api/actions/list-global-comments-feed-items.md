# Money Talks News: List Global Comments Feed Items



```
POST https://connect.mindcloud.co/v2/universal/apps/moneyTalksNews/actions/list-global-comments-feed-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Money Talks News `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moneyTalksNews/actions/list-global-comments-feed-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moneyTalksNews/actions/list-global-comments-feed-items/run', {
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
      "pubDate": "2026-05-07T12:00:00.000Z",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string | RSS author value when present. |
| `description` | string | RSS comment body or excerpt. |
| `guid` | string | Unique RSS comment identifier. |
| `link` | string | Canonical URL for the RSS comment item. |
| `pubDate` | date | RSS publication date. |
| `title` | string | RSS comment item title. |

## Native endpoint

Through the native Money Talks News API, this operation is `GET /comments/feed/` (base URL `https://www.moneytalksnews.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-global-comments-feed-items.md) for the provider-specific parameters and requirements.

