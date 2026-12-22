# ScrapingBot: Get Instagram User by Username



```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingBot/actions/get-instagram-user-by-username/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingBot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingBot/actions/get-instagram-user-by-username/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "instagram"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingBot/actions/get-instagram-user-by-username/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "instagram"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | yes | Instagram username without @. Default: `instagram`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "biography": "string",
      "creditsUsed": 1,
      "duration": "string",
      "follower_count": 1,
      "following_count": 1,
      "full_name": "Ava Chen",
      "id": "string",
      "is_verified": true,
      "media_count": 1,
      "profile_pic_url": "https://example.com",
      "statusCode": 1,
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `biography` | string |  |
| `creditsUsed` | number |  |
| `duration` | string |  |
| `follower_count` | number |  |
| `following_count` | number |  |
| `full_name` | string |  |
| `id` | string |  |
| `is_verified` | boolean |  |
| `media_count` | number |  |
| `profile_pic_url` | string |  |
| `statusCode` | number |  |
| `username` | string |  |

## Native endpoint

Through the native ScrapingBot API, this operation is `POST /instagram` (base URL `https://scrapingbot.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-instagram-user-by-username.md) for the provider-specific parameters and requirements.

