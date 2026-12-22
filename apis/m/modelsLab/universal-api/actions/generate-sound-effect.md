# ModelsLab: Generate Sound Effect

Creates a sound effect in ModelsLab.

```
POST https://connect.mindcloud.co/v2/universal/apps/modelsLab/actions/generate-sound-effect/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ModelsLab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modelsLab/actions/generate-sound-effect/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/modelsLab/actions/generate-sound-effect/run', {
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
| `duration` | string | no | Sound effect duration in seconds. |
| `prompt` | string | no | Description of the sound effect to generate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audio_time": 1,
      "generationTime": 1,
      "id": 1,
      "links": [
        "https://example.com"
      ],
      "message": "string",
      "output": [
        "string"
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audio_time` | number |  |
| `generationTime` | number |  |
| `id` | number |  |
| `links` | array<string> |  |
| `message` | string |  |
| `output` | array<string> |  |
| `status` | string |  |

## Native endpoint

Through the native ModelsLab API, this operation is `POST /v6/voice/sfx` (base URL `https://modelslab.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-sound-effect.md) for the provider-specific parameters and requirements.

