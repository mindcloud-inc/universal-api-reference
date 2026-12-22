# Money Talks News: List Author Feed Items



```
POST https://connect.mindcloud.co/v2/universal/apps/moneyTalksNews/actions/list-author-feed-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Money Talks News `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moneyTalksNews/actions/list-author-feed-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "authorSlug": "money-talks-news"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moneyTalksNews/actions/list-author-feed-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "authorSlug": "money-talks-news"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `authorSlug` | string | yes | Author slug segment used in the Money Talks News author feed URL. Example: `money-talks-news`. |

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
| `description` | string | RSS item description or excerpt. |
| `guid` | string | Unique RSS item identifier. |
| `link` | string | Canonical URL for the RSS item. |
| `pubDate` | date | RSS publication date. |
| `title` | string | RSS item title. |

## Native endpoint

Through the native Money Talks News API, this operation is `GET /author/:authorSlug/feed/` (base URL `https://www.moneytalksnews.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-author-feed-items.md) for the provider-specific parameters and requirements.

