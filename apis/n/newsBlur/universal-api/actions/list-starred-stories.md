# NewsBlur: List Starred Stories

Retrieves starred stories from NewsBlur.

```
POST https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/list-starred-stories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NewsBlur `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/list-starred-stories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/list-starred-stories/run', {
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
| `tag` | string | no | Only load saved stories under a specific tag. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `storyHash` | string<string> | no | Story hash to load from saved stories. NewsBlur supports repeating h up to 100 hashes. |
| `highlights` | boolean | no | Only load stories that have highlighting. |
| `query` | string | no | Search keyword or phrase in saved stories. NewsBlur notes feed search is premium-only. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authenticated": true,
      "feeds": {},
      "message": "string",
      "result": "string",
      "stories": [
        {}
      ],
      "user_id": 1,
      "user_profiles": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authenticated` | boolean | Whether the session is authenticated. |
| `feeds` | object | Related feeds keyed by feed ID. |
| `message` | string | Status message. |
| `result` | string | Result status. |
| `stories` | array<object> | Saved stories. |
| `user_id` | number | Authenticated NewsBlur user ID. |
| `user_profiles` | array<object> | Related user profiles. |

## Native endpoint

Through the native NewsBlur API, this operation is `GET /reader/starred_stories` (base URL `https://www.newsblur.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-starred-stories.md) for the provider-specific parameters and requirements.

