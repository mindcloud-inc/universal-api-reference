# World News API: Extract News

Extracts a news article from a URL using World News API.

```
POST https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/extract-news/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a World News API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/extract-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://www.beijingnews.net/news/278983641/china-beijing-wang-huning-new-zealand-house-of-representatives-speaker-meeting-cn"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/extract-news/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://www.beijingnews.net/news/278983641/china-beijing-wang-huning-new-zealand-house-of-representatives-speaker-meeting-cn"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `analyze` | boolean | no | When true, perform full article analysis during extraction. |
| `url` | string | yes | Article URL to extract structured news data from. Default: `https://www.beijingnews.net/news/278983641/china-beijing-wang-huning-new-zealand-house-of-representatives-speaker-meeting-cn`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "authors": [
        "string"
      ],
      "image": "string",
      "images": [
        {}
      ],
      "language": "string",
      "publish_date": "string",
      "text": "string",
      "title": "string",
      "url": "https://example.com",
      "video": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string | Primary article author. |
| `authors` | array<string> | Article authors. |
| `image` | string | Primary image URL for the article. |
| `images` | array<object> | Images discovered on the article page. |
| `language` | string | Detected article language. |
| `publish_date` | string | Article publish date/time. |
| `text` | string | Extracted article body text. |
| `title` | string | Extracted article title. |
| `url` | string | Canonical article URL. |
| `video` | string | Primary video URL when available. |

## Native endpoint

Through the native World News API API, this operation is `GET /extract-news` (base URL `https://api.worldnewsapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-news.md) for the provider-specific parameters and requirements.

