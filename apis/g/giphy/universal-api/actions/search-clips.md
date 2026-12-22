# Giphy: Search Clips

Finds clips in Giphy by search phrase.

```
POST https://connect.mindcloud.co/v2/universal/apps/giphy/actions/search-clips/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Giphy `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giphy/actions/search-clips/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/giphy/actions/search-clips/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes |  |
| `rating` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "altText": "string",
      "analytics": {},
      "analyticsResponsePayload": "string",
      "duration": 1,
      "embedUrl": "https://example.com",
      "id": "string",
      "images": {},
      "isLowContrast": true,
      "rating": "string",
      "slug": "string",
      "title": "string",
      "url": "https://example.com",
      "user": {},
      "video": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `altText` | string |  |
| `analytics` | object |  |
| `analyticsResponsePayload` | string |  |
| `duration` | number |  |
| `embedUrl` | string |  |
| `id` | string |  |
| `images` | object |  |
| `isLowContrast` | boolean |  |
| `rating` | string |  |
| `slug` | string |  |
| `title` | string |  |
| `url` | string |  |
| `user` | object |  |
| `video` | object |  |

## Native endpoint

Through the native Giphy API, this operation is `GET /v1/clips/search` (base URL `https://api.giphy.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-clips.md) for the provider-specific parameters and requirements.

