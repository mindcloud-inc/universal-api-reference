# TrackYourSocials: List Previous Day Posts

Retrieves yesterday's posts from a social media channel in TrackYourSocials.

```
POST https://connect.mindcloud.co/v2/universal/apps/trackYourSocials/actions/list-previous-day-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrackYourSocials `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackYourSocials/actions/list-previous-day-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userAccount": "https://www.instagram.com/nasa/"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackYourSocials/actions/list-previous-day-posts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userAccount": "https://www.instagram.com/nasa/"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userAccount` | string | yes | URL of the social media channel to fetch yesterday's posts from. Example: `https://www.instagram.com/nasa/`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "posts": {
        "caption": "string",
        "link": "https://example.com",
        "name": "Ava Chen"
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
| `success` | boolean |  |

## Native endpoint

Through the native TrackYourSocials API, this operation is `GET /api/v1/previous-day-posts` (base URL `https://trackyoursocials.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-previous-day-posts.md) for the provider-specific parameters and requirements.

