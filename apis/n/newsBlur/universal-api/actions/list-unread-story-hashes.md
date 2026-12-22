# NewsBlur: List Unread Story Hashes

Retrieves unread story hashes from NewsBlur.

```
POST https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/list-unread-story-hashes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NewsBlur `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/list-unread-story-hashes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/list-unread-story-hashes/run', {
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
| `feedId` | number | no | Feed ID to check. NewsBlur supports repeating feed_id for multiple feeds. |
| `includeTimestamps` | boolean | no | Include timestamps for story dates. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authenticated": true,
      "result": "string",
      "unread_feed_story_hashes": {},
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
| `result` | string | Result status. |
| `unread_feed_story_hashes` | object | Unread story hashes keyed by feed ID; values may include timestamps when requested. |
| `user_id` | number | Authenticated NewsBlur user ID. |

## Native endpoint

Through the native NewsBlur API, this operation is `GET /reader/unread_story_hashes` (base URL `https://www.newsblur.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-unread-story-hashes.md) for the provider-specific parameters and requirements.

