# Scrape Creators: Get Threads Profile

Retrieves a Threads profile from Scrape Creators.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-threads-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrape Creators `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-threads-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "handle": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-threads-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "handle": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `handle` | string | yes | Threads handle |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bio_links": [
        {}
      ],
      "biography": "string",
      "credits_remaining": 1,
      "follower_count": 1,
      "full_name": "Ava Chen",
      "id": "string",
      "is_verified": true,
      "profile_pic_url": "https://example.com",
      "show_text_post_app_badge": true,
      "success": true,
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bio_links` | array<object> |  |
| `biography` | string |  |
| `credits_remaining` | number |  |
| `follower_count` | number |  |
| `full_name` | string |  |
| `id` | string |  |
| `is_verified` | boolean |  |
| `profile_pic_url` | string |  |
| `show_text_post_app_badge` | boolean |  |
| `success` | boolean |  |
| `username` | string |  |

## Native endpoint

Through the native Scrape Creators API, this operation is `GET /v1/threads/profile` (base URL `https://api.scrapecreators.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-threads-profile.md) for the provider-specific parameters and requirements.

