# VideoDB: Get Video Transcription

Retrieves a video transcription from VideoDB.

```
POST https://connect.mindcloud.co/v2/universal/apps/videoDB/actions/get-video-transcription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VideoDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/videoDB/actions/get-video-transcription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/videoDB/actions/get-video-transcription/run', {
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
| `videoId` | string | no | Video ID whose transcription should be retrieved. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "text": "string",
      "word_timestamps": [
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
| `text` | string | Transcript text. |
| `word_timestamps` | array<object> | Word timestamp segments. |

## Native endpoint

Through the native VideoDB API, this operation is `GET /video/:video_id/transcription/` (base URL `https://api.videodb.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video-transcription.md) for the provider-specific parameters and requirements.

