# Uberduck: Text To Speech

Creates speech audio in Uberduck from input text.

```
POST https://connect.mindcloud.co/v2/universal/apps/uberduck/actions/text-to-speech/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uberduck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uberduck/actions/text-to-speech/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string",
    "voice": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uberduck/actions/text-to-speech/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string",
      "voice": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | The text to convert to speech. |
| `voice` | string | yes | The voice ID to use for speech generation. |
| `model` | string | no | Optional model ID. If omitted, Uberduck selects a compatible default model. |
| `outputFormat` | string | no | Optional output format such as mp3. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `extended` | string | no | Optional JSON object for shared advanced controls such as speed, pitch, or emotion. |
| `modelSpecific` | string | no | Optional JSON object for model-specific controls such as Polly engine or Google speaking rate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audioUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audioUrl` | string | URL of the generated audio file. |

## Native endpoint

Through the native Uberduck API, this operation is `POST /v1/text-to-speech` (base URL `https://api.uberduck.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/text-to-speech.md) for the provider-specific parameters and requirements.

