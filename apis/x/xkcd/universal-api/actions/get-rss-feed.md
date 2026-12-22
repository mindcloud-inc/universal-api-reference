# Xkcd: Get RSS Feed

Retrieves the RSS comic feed from Xkcd.

```
POST https://connect.mindcloud.co/v2/universal/apps/xkcd/actions/get-rss-feed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xkcd `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xkcd/actions/get-rss-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xkcd/actions/get-rss-feed/run', {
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
      "guid": "string",
      "item": [
        {}
      ],
      "language": "string",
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
| `description` | string | RSS channel description or item HTML description. |
| `guid` | string | RSS item stable URL identifier. |
| `item` | array<object> | RSS comic feed entries. |
| `language` | string | RSS feed language. |
| `link` | string | RSS channel or item URL. |
| `pubDate` | string | RSS item publication date. |
| `title` | string | RSS channel or item title. |

## Native endpoint

Through the native Xkcd API, this operation is `GET /rss.xml` (base URL `https://xkcd.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-rss-feed.md) for the provider-specific parameters and requirements.

