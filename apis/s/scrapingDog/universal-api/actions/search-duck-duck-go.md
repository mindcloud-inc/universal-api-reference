# ScrapingDog: Search DuckDuckGo

Retrieves DuckDuckGo search results through ScrapingDog.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-duck-duck-go/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingDog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-duck-duck-go/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-duck-duck-go/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Search query for DuckDuckGo. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "next_page_token": "string",
      "organic_results": {
        "displayed_link": "https://example.com",
        "link": "https://example.com",
        "rank": 1,
        "snippet": "string",
        "title": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `next_page_token` | string |  |
| `organic_results` | array<object> |  |
| `organic_results.displayed_link` | string |  |
| `organic_results.link` | string |  |
| `organic_results.rank` | number |  |
| `organic_results.snippet` | string |  |
| `organic_results.title` | string |  |

## Native endpoint

Through the native ScrapingDog API, this operation is `GET /duckduckgo/search` (base URL `https://api.scrapingdog.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-duck-duck-go.md) for the provider-specific parameters and requirements.

