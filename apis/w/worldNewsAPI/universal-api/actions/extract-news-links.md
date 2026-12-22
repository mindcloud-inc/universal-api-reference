# World News API: Extract News Links

Extracts news article links from a website using World News API.

```
POST https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/extract-news-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a World News API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/extract-news-links/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/extract-news-links/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `analyze` | boolean | no | When true, analyze extracted links in more detail. |
| `url` | string | yes | Website or article URL to extract news links from. Default: `https://www.cnn.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "news_links": [
        "https://example.com"
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `news_links` | array<string> | Extracted news article links. |
| `status` | string | Extraction status. |

## Native endpoint

Through the native World News API API, this operation is `GET /extract-news-links` (base URL `https://api.worldnewsapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-news-links.md) for the provider-specific parameters and requirements.

