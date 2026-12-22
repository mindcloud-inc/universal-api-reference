# ScrapingDog: Search Google Videos

Retrieves Google Videos search results through ScrapingDog.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-google-videos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingDog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-google-videos/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-google-videos/run', {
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
| `query` | string | yes | Search query for Google Videos. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {
        "current": "string",
        "next": "string",
        "page_no": {
          "2": "string",
          "3": "string",
          "4": "string",
          "5": "string",
          "6": "string",
          "7": "string",
          "8": "string",
          "9": "string",
          "10": "string"
        }
      },
      "scrapingdog_pagination": {
        "current": "string",
        "page_no": {
          "2": "string",
          "3": "string",
          "4": "string",
          "5": "string",
          "6": "string",
          "7": "string",
          "8": "string",
          "9": "string",
          "10": "string"
        }
      },
      "video_results": {
        "displayed_link": "https://example.com",
        "link": "https://example.com",
        "rank": "string",
        "thumbnail": "string",
        "time": "string",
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
| `pagination` | object |  |
| `pagination.current` | string |  |
| `pagination.next` | string |  |
| `pagination.page_no` | object |  |
| `pagination.page_no.10` | string |  |
| `pagination.page_no.2` | string |  |
| `pagination.page_no.3` | string |  |
| `pagination.page_no.4` | string |  |
| `pagination.page_no.5` | string |  |
| `pagination.page_no.6` | string |  |
| `pagination.page_no.7` | string |  |
| `pagination.page_no.8` | string |  |
| `pagination.page_no.9` | string |  |
| `scrapingdog_pagination` | object |  |
| `scrapingdog_pagination.current` | string |  |
| `scrapingdog_pagination.page_no` | object |  |
| `scrapingdog_pagination.page_no.10` | string |  |
| `scrapingdog_pagination.page_no.2` | string |  |
| `scrapingdog_pagination.page_no.3` | string |  |
| `scrapingdog_pagination.page_no.4` | string |  |
| `scrapingdog_pagination.page_no.5` | string |  |
| `scrapingdog_pagination.page_no.6` | string |  |
| `scrapingdog_pagination.page_no.7` | string |  |
| `scrapingdog_pagination.page_no.8` | string |  |
| `scrapingdog_pagination.page_no.9` | string |  |
| `video_results` | array<object> |  |
| `video_results.displayed_link` | string |  |
| `video_results.link` | string |  |
| `video_results.rank` | string |  |
| `video_results.thumbnail` | string |  |
| `video_results.time` | string |  |
| `video_results.title` | string |  |

## Native endpoint

Through the native ScrapingDog API, this operation is `GET /google_videos` (base URL `https://api.scrapingdog.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-google-videos.md) for the provider-specific parameters and requirements.

