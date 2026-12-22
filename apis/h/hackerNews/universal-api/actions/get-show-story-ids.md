# Hacker News: Get Show Story IDs

Retrieves Show HN story IDs from Hacker News.

```
POST https://connect.mindcloud.co/v2/universal/apps/hackerNews/actions/get-show-story-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hacker News `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hackerNews/actions/get-show-story-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hackerNews/actions/get-show-story-ids/run', {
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
      "value": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | array<number> | Ordered list of Show HN item IDs. |

## Native endpoint

Through the native Hacker News API, this operation is `GET /showstories.json` (base URL `https://hacker-news.firebaseio.com/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-show-story-ids.md) for the provider-specific parameters and requirements.

