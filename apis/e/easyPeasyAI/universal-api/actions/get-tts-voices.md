# Easy-Peasy.AI: Get TTS Voices

Retrieves TTS voices from Easy-Peasy.AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyPeasyAI/actions/get-tts-voices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Easy-Peasy.AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPeasyAI/actions/get-tts-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPeasyAI/actions/get-tts-voices/run', {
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
| `accent` | string | no | Optional accent used to filter voices. |
| `includeCustom` | boolean | no | Include account-specific custom voices in the response when available. |
| `language` | string | no | Optional language code used to filter voices. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Easy-Peasy.AI API returns.

## Native endpoint

Through the native Easy-Peasy.AI API, this operation is `GET /api/get-text-to-speech-voices` (base URL `https://easy-peasy.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tts-voices.md) for the provider-specific parameters and requirements.

