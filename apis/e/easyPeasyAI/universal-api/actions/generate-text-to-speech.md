# Easy-Peasy.AI: Generate Text-to-Speech

Generates speech audio in Easy-Peasy.AI from text.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyPeasyAI/actions/generate-text-to-speech/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Easy-Peasy.AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPeasyAI/actions/generate-text-to-speech/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string",
    "voiceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPeasyAI/actions/generate-text-to-speech/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string",
      "voiceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | The text to synthesize into speech. |
| `voiceId` | string | yes | The voice identifier returned by the TTS voice endpoints. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Easy-Peasy.AI API returns.

## Native endpoint

Through the native Easy-Peasy.AI API, this operation is `POST /api/generate-text-to-speech` (base URL `https://easy-peasy.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-text-to-speech.md) for the provider-specific parameters and requirements.

