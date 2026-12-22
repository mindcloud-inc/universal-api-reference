# Scrape Creators: Get YouTube Video Details

Retrieves YouTube video or Short details from Scrape Creators.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-you-tube-video-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrape Creators `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-you-tube-video-details/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-you-tube-video-details/run', {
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
| `url` | string | yes | YouTube video or short URL |

## Response

```json
{
  "success": true,
  "data": [
    {
      "captionTracks": [
        {}
      ],
      "channel": {},
      "credits_remaining": 1,
      "description": "string",
      "durationFormatted": "string",
      "durationMs": 1,
      "genre": "string",
      "id": "string",
      "keywords": [
        "string"
      ],
      "publishDate": "string",
      "success": true,
      "thumbnail": "string",
      "title": "string",
      "type": "string",
      "watchNextVideos": [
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
| `captionTracks` | array<object> |  |
| `channel` | object |  |
| `credits_remaining` | number |  |
| `description` | string |  |
| `durationFormatted` | string |  |
| `durationMs` | number |  |
| `genre` | string |  |
| `id` | string |  |
| `keywords` | array<string> |  |
| `publishDate` | string |  |
| `success` | boolean |  |
| `thumbnail` | string |  |
| `title` | string |  |
| `type` | string |  |
| `watchNextVideos` | array<object> |  |

## Native endpoint

Through the native Scrape Creators API, this operation is `GET /v1/youtube/video` (base URL `https://api.scrapecreators.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-you-tube-video-details.md) for the provider-specific parameters and requirements.

