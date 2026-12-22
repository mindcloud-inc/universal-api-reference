# GAN.AI: List Text to Speech History

Retrieves text-to-speech generation history from GAN.AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/list-text-to-speech-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GAN.AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/list-text-to-speech-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/list-text-to-speech-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "audioFile": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "inferenceId": "string",
      "likeStatus": "string",
      "modelType": "string",
      "ttsInputText": "string",
      "voiceName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audioFile` | string |  |
| `createdAt` | date |  |
| `inferenceId` | string |  |
| `likeStatus` | string |  |
| `modelType` | string |  |
| `ttsInputText` | string |  |
| `voiceName` | string |  |

## Native endpoint

Through the native GAN.AI API, this operation is `GET /v1/tts/history` (base URL `https://os.gan.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-text-to-speech-history.md) for the provider-specific parameters and requirements.

