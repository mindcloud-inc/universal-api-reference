# TrackYourSocials: List Last N Posts

Retrieves the last N posts from a social profile in TrackYourSocials.

```
POST https://connect.mindcloud.co/v2/universal/apps/trackYourSocials/actions/list-last-n-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrackYourSocials `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackYourSocials/actions/list-last-n-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userAccount": "@handle (or full URL)"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackYourSocials/actions/list-last-n-posts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userAccount": "@handle (or full URL)"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `n` | number | no | Number of posts to return. Supported range: 1 to 200. Default: `10`. Example: `10`. |
| `userAccount` | string | yes | Profile URL or handle for the social media account. Example: `@handle (or full URL)`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "posts": {
        "caption": "string",
        "link": "https://example.com",
        "name": "Ava Chen",
        "platform": "string",
        "posted_at": "2026-05-07T12:00:00.000Z"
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
| `posts.caption` | string |  |
| `posts.link` | string |  |
| `posts.name` | string |  |
| `posts.platform` | string |  |
| `posts.posted_at` | date |  |
| `success` | boolean |  |

## Native endpoint

Through the native TrackYourSocials API, this operation is `GET /api/v1/last-n-posts` (base URL `https://trackyoursocials.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-last-n-posts.md) for the provider-specific parameters and requirements.

