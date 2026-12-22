# Planet Money Podcast: List Recent Episodes

Retrieves the latest Planet Money episodes from the NPR RSS feed.

```
POST https://connect.mindcloud.co/v2/universal/apps/planetMoneyPodcast/actions/list-recent-episodes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planet Money Podcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planetMoneyPodcast/actions/list-recent-episodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planetMoneyPodcast/actions/list-recent-episodes/run', {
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
      "data": {
        "data": [
          1
        ],
        "type": "string"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Raw XML feed payload returned as a Buffer-like object. |
| `data.data` | array<number> | Byte array containing the raw XML feed response body. |
| `data.type` | string | Node.js buffer marker for the payload container. |
| `success` | boolean | Whether the RSS feed request succeeded. |

## Native endpoint

Through the native Planet Money Podcast API, this operation is `GET /podcast.xml` (base URL `https://feeds.npr.org/510289`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-recent-episodes.md) for the provider-specific parameters and requirements.

