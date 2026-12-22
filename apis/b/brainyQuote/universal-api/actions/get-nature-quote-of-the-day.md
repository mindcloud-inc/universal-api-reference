# BrainyQuote: Get Nature Quote of the Day

Retrieves the BrainyQuote nature quote of the day feed.

```
POST https://connect.mindcloud.co/v2/universal/apps/brainyQuote/actions/get-nature-quote-of-the-day/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BrainyQuote `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brainyQuote/actions/get-nature-quote-of-the-day/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brainyQuote/actions/get-nature-quote-of-the-day/run', {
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
      "description": "string",
      "guid": "https://example.com",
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
| `description` | string | Quote text exactly as provided by the BrainyQuote RSS feed. |
| `guid` | string | Stable BrainyQuote RSS item identifier. |
| `link` | string | BrainyQuote author page URL included with the RSS item. |
| `pubDate` | date | RSS publication date for the quote item. |
| `title` | string | Author name for the quote item. |

## Native endpoint

Through the native BrainyQuote API, this operation is `GET /link/quotena.rss` (base URL `https://www.brainyquote.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-nature-quote-of-the-day.md) for the provider-specific parameters and requirements.

