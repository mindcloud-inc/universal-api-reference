# NewsBlur: Get Original Text

Retrieves a story's original text from NewsBlur.

```
POST https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/get-original-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NewsBlur `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/get-original-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "storyHash": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/get-original-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "storyHash": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `storyHash` | string | yes | Story hash to fetch extracted full text for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authenticated": true,
      "failed": true,
      "feed_id": 1,
      "original_text": "string",
      "result": "string",
      "story_hash": "string",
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
| `failed` | boolean | Whether extraction failed. |
| `feed_id` | number | Feed ID. |
| `original_text` | string | Extracted original story text or HTML. |
| `result` | string | Result status. |
| `story_hash` | string | Story hash. |
| `user_id` | number | Authenticated NewsBlur user ID. |

## Native endpoint

Through the native NewsBlur API, this operation is `GET /rss_feeds/original_text` (base URL `https://www.newsblur.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-original-text.md) for the provider-specific parameters and requirements.

