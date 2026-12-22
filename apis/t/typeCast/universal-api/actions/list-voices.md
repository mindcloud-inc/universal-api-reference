# TypeCast: List Voices

Retrieves available voices from TypeCast.

```
POST https://connect.mindcloud.co/v2/universal/apps/typeCast/actions/list-voices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TypeCast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeCast/actions/list-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typeCast/actions/list-voices/run', {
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
| `model` | list | no | Filter voices by supported TTS model. One of: `ssfm-v21`, `ssfm-v30`. |
| `gender` | list | no | Filter voices by gender. One of: `female`, `male`. |
| `age` | list | no | Filter voices by age group. One of: `child`, `elder`, `middle_age`, `teenager`, `young_adult`. |
| `useCases` | list | no | Filter voices by use case category. One of: `Ads`, `Anime`, `Announcer`, `Audiobook`, `Conversational`, `Documentary`, `E-learning`, `Game`, `News`, `Podcast`, `Rapper`, `Tiktok/Reels`, `Voicemail`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "age": "string",
      "gender": "string",
      "models": [
        {
          "emotions": [
            "string"
          ],
          "version": "string"
        }
      ],
      "useCases": [
        "string"
      ],
      "voiceId": "string",
      "voiceName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `age` | string | Voice age group classification when available. |
| `gender` | string | Voice gender classification when available. |
| `models` | array<object> | Supported TTS models for the voice. |
| `models[].emotions` | array<string> | Emotion presets supported by the model. |
| `models[].version` | string | Supported TTS model version. |
| `useCases` | array<string> | Voice use case categories. |
| `voiceId` | string | Unique TypeCast voice identifier. |
| `voiceName` | string | Human-readable voice name. |

## Native endpoint

Through the native TypeCast API, this operation is `GET /v2/voices` (base URL `https://api.typecast.ai/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-voices.md) for the provider-specific parameters and requirements.

