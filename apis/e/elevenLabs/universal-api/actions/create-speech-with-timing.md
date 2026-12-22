# ElevenLabs: Create Speech with Timing

Creates speech audio with timestamps in ElevenLabs.

```
POST https://connect.mindcloud.co/v2/universal/apps/elevenLabs/actions/create-speech-with-timing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ElevenLabs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elevenLabs/actions/create-speech-with-timing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "voiceId": "string",
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/elevenLabs/actions/create-speech-with-timing/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "voiceId": "string",
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `voiceId` | string | yes | The voice identifier. |
| `text` | string | yes | The text to synthesize. |
| `modelId` | string | no |  |
| `languageCode` | string | no |  |
| `seed` | number | no |  |
| `outputFormat` | string | no |  |
| `enableLogging` | boolean | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ElevenLabs API returns.

## Native endpoint

Through the native ElevenLabs API, this operation is `POST /text-to-speech/:voice_id/with-timestamps` (base URL `https://api.elevenlabs.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-speech-with-timing.md) for the provider-specific parameters and requirements.

