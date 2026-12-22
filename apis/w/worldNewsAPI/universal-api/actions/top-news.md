# World News API: Top News

Retrieves top news headlines from World News API.

```
POST https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/top-news/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a World News API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/top-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "language": "en",
    "sourceCountry": "us"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/top-news/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "language": "en",
      "sourceCountry": "us"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | date | no | Date to retrieve top news for. |
| `headlinesOnly` | boolean | no | When true, return headline-only results. |
| `language` | string | yes | Two-letter language code for returned headlines. Default: `en`. |
| `maxNewsPerCluster` | number | no | Maximum number of articles to include in each top-news cluster. |
| `sourceCountry` | string | yes | Two-letter country code for the news source country. Default: `us`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "language": "string",
      "top_news": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string | Country code used for the top news response. |
| `language` | string | Language code used for the top news response. |
| `top_news` | array<object> | Clusters of top news articles for the selected country and language. |

## Native endpoint

Through the native World News API API, this operation is `GET /top-news` (base URL `https://api.worldnewsapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/top-news.md) for the provider-specific parameters and requirements.

