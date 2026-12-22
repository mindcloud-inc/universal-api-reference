# Hume AI: Synthesize Speech JSON

Synthesizes speech in Hume AI and returns JSON audio.

```
POST https://connect.mindcloud.co/v2/universal/apps/humeAI/actions/synthesize-speech-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hume AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/humeAI/actions/synthesize-speech-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "utterances[0].text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/humeAI/actions/synthesize-speech-json/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "utterances[0].text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `format.type` | string | no | Audio format type. |
| `numGenerations` | string | no | Number of generations to produce. |
| `utterances[0].text` | string | yes | Text to synthesize. |
| `utterances[0].voice.name` | string | no | Voice name. |
| `utterances[0].voice.provider` | string | no | Voice provider. |
| `utterances[0].description` | string | no | Delivery description for the utterance. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "generations": [
        {}
      ],
      "requestId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `generations` | array<object> | Generated audio payloads. |
| `requestId` | string | Synthesis request ID. |

## Native endpoint

Through the native Hume AI API, this operation is `POST /v0/tts` (base URL `https://api.hume.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/synthesize-speech-json.md) for the provider-specific parameters and requirements.

