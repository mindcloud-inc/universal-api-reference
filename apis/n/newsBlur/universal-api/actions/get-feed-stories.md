# NewsBlur: Get Feed Stories

Retrieves stories from a feed in NewsBlur.

```
POST https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/get-feed-stories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NewsBlur `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/get-feed-stories/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/get-feed-stories/run', {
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
| `id` | number | yes | Feed ID to retrieve stories from. |
| `order` | string | no | Story order: newest or oldest. One of: `0`, `1`. |
| `readFilter` | string | no | Show all stories or only unread stories. One of: `0`, `1`. |
| `includeStoryContent` | boolean | no | Include story content in the response. Default: `true`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateFilterStart` | date | no | Only include stories published on or after this date in YYYY-MM-DD format. |
| `dateFilterEnd` | date | no | Only include stories published on or before this date in YYYY-MM-DD format. |
| `includeHidden` | boolean | no | Include hidden stories. |
| `query` | string | no | Search keyword or phrase in the feed. NewsBlur notes feed search is premium-only. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authenticated": true,
      "classifiers": {},
      "feed_address": "string",
      "feed_id": 1,
      "feed_title": "string",
      "result": "string",
      "stories": [
        {}
      ],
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
| `classifiers` | object | Feed intelligence classifiers. |
| `feed_address` | string | Feed RSS URL. |
| `feed_id` | number | Feed ID. |
| `feed_title` | string | Feed title. |
| `result` | string | Result status. |
| `stories` | array<object> | Stories returned for the feed. |
| `user_id` | number | Authenticated NewsBlur user ID. |

## Native endpoint

Through the native NewsBlur API, this operation is `GET /reader/feed/:id` (base URL `https://www.newsblur.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-feed-stories.md) for the provider-specific parameters and requirements.

