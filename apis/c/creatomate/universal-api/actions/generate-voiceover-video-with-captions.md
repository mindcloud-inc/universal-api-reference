# Creatomate: Generate Voiceover Video With Captions

Creates a voiceover video with captions in Creatomate.

```
POST https://connect.mindcloud.co/v2/universal/apps/creatomate/actions/generate-voiceover-video-with-captions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Creatomate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/creatomate/actions/generate-voiceover-video-with-captions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "voiceoverText": "This text is read aloud!"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/creatomate/actions/generate-voiceover-video-with-captions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "voiceoverText": "This text is read aloud!"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `voiceoverText` | string | yes | Text to synthesize into the voiceover audio. Example: `This text is read aloud!`. |
| `transcriptEffect` | string | no | Caption animation effect applied to the transcript. Default: `highlight`. Example: `highlight`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `voiceProvider` | string | no | Creatomate provider string for the speech engine and voice selection. Default: `elevenlabs model_id=eleven_multilingual_v2 voice_id=XrExE9yKIg1WjnnlVkGX stability=0.75`. Example: `elevenlabs model_id=eleven_multilingual_v2 voice_id=XrExE9yKIg1WjnnlVkGX stability=0.75`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "outputFormat": "string",
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Creatomate render ID. |
| `outputFormat` | string | Output format requested for the render. |
| `status` | string | Current render status returned by Creatomate. |
| `url` | string | Direct URL for the rendered output file. |

## Native endpoint

Through the native Creatomate API, this operation is `POST /v2/renders` (base URL `https://api.creatomate.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-voiceover-video-with-captions.md) for the provider-specific parameters and requirements.

