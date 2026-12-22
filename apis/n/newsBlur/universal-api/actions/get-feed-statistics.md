# NewsBlur: Get Feed Statistics

Retrieves feed statistics from NewsBlur.

```
POST https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/get-feed-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NewsBlur `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/get-feed-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/get-feed-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Feed ID for statistics. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authenticated": true,
      "average_stories_per_month": 1,
      "feed_address": "string",
      "feed_id": 1,
      "feed_link": "https://example.com",
      "feed_title": "string",
      "num_subscribers": 1,
      "result": "string",
      "stories_last_month": 1,
      "user_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authenticated` | boolean | Whether the session is authenticated. |
| `average_stories_per_month` | number | Average monthly story count. |
| `feed_address` | string | Feed RSS URL. |
| `feed_id` | number | Feed ID. |
| `feed_link` | string | Feed website URL. |
| `feed_title` | string | Feed title. |
| `num_subscribers` | number | Subscriber count. |
| `result` | string | Result status. |
| `stories_last_month` | number | Stories published last month. |
| `user_id` | number | Authenticated NewsBlur user ID. |

## Native endpoint

Through the native NewsBlur API, this operation is `GET /rss_feeds/statistics/:id` (base URL `https://www.newsblur.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-feed-statistics.md) for the provider-specific parameters and requirements.

