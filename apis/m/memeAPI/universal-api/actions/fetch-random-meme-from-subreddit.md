# Meme API: Fetch Random Meme From Subreddit



```
POST https://connect.mindcloud.co/v2/universal/apps/memeAPI/actions/fetch-random-meme-from-subreddit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Meme API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/memeAPI/actions/fetch-random-meme-from-subreddit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subreddit": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/memeAPI/actions/fetch-random-meme-from-subreddit/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subreddit": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subreddit` | string | yes | Required subreddit name. |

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

Through the native Meme API API, this operation is `GET /gimme/:subreddit` (base URL `https://meme-api.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-random-meme-from-subreddit.md) for the provider-specific parameters and requirements.

