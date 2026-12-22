# Scrape Creators: Get YouTube Transcript

Retrieves a YouTube video transcript from Scrape Creators.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-you-tube-transcript/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrape Creators `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-you-tube-transcript/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-you-tube-transcript/run', {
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
| `url` | string | yes | YouTube video URL |
| `language` | string | no | Transcript language |

## Response

```json
{
  "success": true,
  "data": [
    {
      "captionTracks": [
        {}
      ],
      "credits_remaining": 1,
      "language": "string",
      "success": true,
      "transcript": [
        {}
      ],
      "transcript_only_text": "string",
      "type": "string",
      "url": "https://example.com",
      "videoId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `captionTracks` | array<object> |  |
| `credits_remaining` | number |  |
| `language` | string |  |
| `success` | boolean |  |
| `transcript` | array<object> |  |
| `transcript_only_text` | string |  |
| `type` | string |  |
| `url` | string |  |
| `videoId` | string |  |

## Native endpoint

Through the native Scrape Creators API, this operation is `GET /v1/youtube/video/transcript` (base URL `https://api.scrapecreators.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-you-tube-transcript.md) for the provider-specific parameters and requirements.

