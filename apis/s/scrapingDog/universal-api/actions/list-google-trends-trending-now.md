# ScrapingDog: List Google Trends Trending Now

Retrieves trending-now topics from Google Trends through ScrapingDog.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/list-google-trends-trending-now/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingDog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/list-google-trends-trending-now/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/list-google-trends-trending-now/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `geo` | string | no | Geographic origin for trending-now results, such as US. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "trending_searches": {
        "active": true,
        "end_timestamp": "string",
        "id": [
          1
        ],
        "increase_percentage": 1,
        "search_volume": 1,
        "start_timestamp": 1,
        "title": "string",
        "trend_breakdown": [
          "string"
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `trending_searches` | array<object> |  |
| `trending_searches.active` | boolean |  |
| `trending_searches.end_timestamp` | string |  |
| `trending_searches.id` | array<number> |  |
| `trending_searches.increase_percentage` | number |  |
| `trending_searches.search_volume` | number |  |
| `trending_searches.start_timestamp` | number |  |
| `trending_searches.title` | string |  |
| `trending_searches.trend_breakdown` | array<string> |  |

## Native endpoint

Through the native ScrapingDog API, this operation is `GET /google_trends/trending_now` (base URL `https://api.scrapingdog.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-google-trends-trending-now.md) for the provider-specific parameters and requirements.

