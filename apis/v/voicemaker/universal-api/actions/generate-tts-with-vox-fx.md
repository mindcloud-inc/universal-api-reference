# Voicemaker: Generate TTS with VoxFX

Creates synthesized speech with VoxFX in Voicemaker.

```
POST https://connect.mindcloud.co/v2/universal/apps/voicemaker/actions/generate-tts-with-vox-fx/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voicemaker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voicemaker/actions/generate-tts-with-vox-fx/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "voiceId": "string",
    "languageCode": "string",
    "text": "string",
    "voxFx": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voicemaker/actions/generate-tts-with-vox-fx/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "voiceId": "string",
      "languageCode": "string",
      "text": "string",
      "voxFx": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `voiceId` | string | yes | Voice ID to synthesize with. |
| `languageCode` | string | yes | Language code for the selected voice. |
| `text` | string | yes | Text or SSML content to convert to speech. |
| `outputFormat` | string | no | Audio format such as mp3 or wav. |
| `voxFx` | object | yes | VoxFX configuration object including presetId and optional effects overrides. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "path": "string",
      "remainChars": 1,
      "remainKeyChars": 1,
      "success": true,
      "usedChars": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `path` | string |  |
| `remainChars` | number |  |
| `remainKeyChars` | number |  |
| `success` | boolean |  |
| `usedChars` | number |  |

## Native endpoint

Through the native Voicemaker API, this operation is `POST api/v1/voice/convert` (base URL `https://developer.voicemaker.in`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-tts-with-vox-fx.md) for the provider-specific parameters and requirements.

