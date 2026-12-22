# Humor API: Get Random Meme



```
POST https://connect.mindcloud.co/v2/universal/apps/humorAPI/actions/get-random-meme/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Humor API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/humorAPI/actions/get-random-meme/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/humorAPI/actions/get-random-meme/run', {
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
| `keywords` | string | no | Comma-separated words that must occur in the meme. |
| `keywordsInImage` | boolean | no | Whether keywords must occur in the image. |
| `mediaType` | string | no | Media type, such as image, video, jpg, png, or gif. |
| `minRating` | number | no | Minimum meme rating between 0 and 10. |
| `maxAgeDays` | number | no | Maximum meme age in days. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "height": 1,
      "id": 1,
      "ratio": 1,
      "type": "string",
      "url": "https://example.com",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `height` | number |  |
| `id` | number |  |
| `ratio` | number |  |
| `type` | string |  |
| `url` | string |  |
| `width` | number |  |

## Native endpoint

Through the native Humor API API, this operation is `GET /memes/random` (base URL `https://api.humorapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-meme.md) for the provider-specific parameters and requirements.

