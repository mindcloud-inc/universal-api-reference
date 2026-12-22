# NewsBlur: Refresh Feed Counts

Retrieves unread feed counts from NewsBlur.

```
POST https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/refresh-feed-counts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NewsBlur `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/refresh-feed-counts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/refresh-feed-counts/run', {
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
      "authenticated": true,
      "feeds": {},
      "result": "string",
      "social_feeds": {},
      "starred_count": 1,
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
| `feeds` | object | Feed counts keyed by feed ID. |
| `result` | string | Result status. |
| `social_feeds` | object | Social feed counts keyed by ID. |
| `starred_count` | number | Total saved story count. |
| `user_id` | number | Authenticated NewsBlur user ID. |

## Native endpoint

Through the native NewsBlur API, this operation is `GET /reader/refresh_feeds` (base URL `https://www.newsblur.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/refresh-feed-counts.md) for the provider-specific parameters and requirements.

