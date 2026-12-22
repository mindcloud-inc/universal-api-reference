# Meme API: Fetch Random Meme



```
POST https://connect.mindcloud.co/v2/universal/apps/memeAPI/actions/fetch-random-meme/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Meme API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/memeAPI/actions/fetch-random-meme/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/memeAPI/actions/fetch-random-meme/run', {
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
      "author": "string",
      "nsfw": true,
      "postLink": "https://example.com",
      "spoiler": true,
      "subreddit": "string",
      "title": "string",
      "ups": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string |  |
| `nsfw` | boolean |  |
| `postLink` | string |  |
| `spoiler` | boolean |  |
| `subreddit` | string |  |
| `title` | string |  |
| `ups` | number |  |
| `url` | string |  |

## Native endpoint

Through the native Meme API API, this operation is `GET /gimme` (base URL `https://meme-api.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-random-meme.md) for the provider-specific parameters and requirements.

