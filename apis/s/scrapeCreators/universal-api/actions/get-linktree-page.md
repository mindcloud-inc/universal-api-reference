# Scrape Creators: Get Linktree Page

Retrieves a Linktree page from Scrape Creators.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-linktree-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrape Creators `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-linktree-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-linktree-page/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Linktree URL |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apple_music": "string",
      "credits_remaining": 1,
      "description": "string",
      "email_address": "ava@example.com",
      "id": 1,
      "instagram": "string",
      "linkPlatforms": [
        "https://example.com"
      ],
      "links": [
        {}
      ],
      "profilePictureUrl": "https://example.com",
      "soundcloud": "string",
      "spotify": "string",
      "success": true,
      "tiktok": "string",
      "timezone": "string",
      "username": "Ava Chen",
      "verticals": [
        "string"
      ],
      "youtube": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apple_music` | string |  |
| `credits_remaining` | number |  |
| `description` | string |  |
| `email_address` | string |  |
| `id` | number |  |
| `instagram` | string |  |
| `linkPlatforms` | array<string> |  |
| `links` | array<object> |  |
| `profilePictureUrl` | string |  |
| `soundcloud` | string |  |
| `spotify` | string |  |
| `success` | boolean |  |
| `tiktok` | string |  |
| `timezone` | string |  |
| `username` | string |  |
| `verticals` | array<string> |  |
| `youtube` | string |  |

## Native endpoint

Through the native Scrape Creators API, this operation is `GET /v1/linktree` (base URL `https://api.scrapecreators.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-linktree-page.md) for the provider-specific parameters and requirements.

