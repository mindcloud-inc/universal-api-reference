# LLMLayer: Get YouTube Transcript by Language

Retrieves a YouTube transcript by language from LLMLayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/get-youtube-transcript-by-language/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LLMLayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/get-youtube-transcript-by-language/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://youtube.com/watch?v=...",
    "language": "es"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/get-youtube-transcript-by-language/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://youtube.com/watch?v=...",
      "language": "es"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | YouTube video URL. Example: `https://youtube.com/watch?v=...`. |
| `language` | string | yes | Transcript language to request. Example: `es`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "cost": 1,
      "date": "string",
      "description": "string",
      "language": "string",
      "likes": 1,
      "title": "string",
      "transcript": "string",
      "url": "https://example.com",
      "views": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string | Video author. |
| `cost` | number | LLMLayer request cost. |
| `date` | string | Video publication date. |
| `description` | string | Video description. |
| `language` | string | Transcript language. |
| `likes` | number | Like count. |
| `title` | string | Video title. |
| `transcript` | string | Extracted YouTube transcript text. |
| `url` | string | YouTube URL. |
| `views` | number | View count. |

## Native endpoint

Through the native LLMLayer API, this operation is `POST /api/v2/youtube_transcript` (base URL `https://api.llmlayer.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-youtube-transcript-by-language.md) for the provider-specific parameters and requirements.

