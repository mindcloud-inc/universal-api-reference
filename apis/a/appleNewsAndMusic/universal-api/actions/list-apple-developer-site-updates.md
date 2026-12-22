# Apple News and Music: List Apple Developer Site Updates

Retrieves Apple Developer site updates from the official RSS feed.

```
POST https://connect.mindcloud.co/v2/universal/apps/appleNewsAndMusic/actions/list-apple-developer-site-updates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apple News and Music `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appleNewsAndMusic/actions/list-apple-developer-site-updates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appleNewsAndMusic/actions/list-apple-developer-site-updates/run', {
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
      "rawXml": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `rawXml` | string | Raw RSS or Atom XML returned by Apple's public feed. |

## Native endpoint

Through the native Apple News and Music API, this operation is `GET https://developer.apple.com/news/site-updates/rss/site-updates.rss` (base URL `https://itunes.apple.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-apple-developer-site-updates.md) for the provider-specific parameters and requirements.

