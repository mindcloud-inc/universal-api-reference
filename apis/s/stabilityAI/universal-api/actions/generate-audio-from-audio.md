# Stability AI: Generate Audio From Audio

Creates audio in Stability AI from an audio sample.

```
POST https://connect.mindcloud.co/v2/universal/apps/stabilityAI/actions/generate-audio-from-audio/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stability AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stabilityAI/actions/generate-audio-from-audio/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "prompt": "string",
    "audio": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stabilityAI/actions/generate-audio-from-audio/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "prompt": "string",
      "audio": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `prompt` | string | yes | Text prompt describing the desired audio transformation. |
| `audio` | file | yes | Source audio file to transform. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audio": "string",
      "finish_reason": "string",
      "seed": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audio` | string | Generated audio encoded as base64. |
| `finish_reason` | string | Reason the generation finished. |
| `seed` | number | Seed used for the generation. |

## Native endpoint

Through the native Stability AI API, this operation is `POST /v2beta/audio/stable-audio-2/audio-to-audio` (base URL `https://api.stability.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-audio-from-audio.md) for the provider-specific parameters and requirements.

