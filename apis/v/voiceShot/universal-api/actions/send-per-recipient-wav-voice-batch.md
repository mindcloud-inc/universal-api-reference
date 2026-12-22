# VoiceShot: Send Per-Recipient WAV Voice Batch

Creates per-recipient WAV voice calls in VoiceShot.

```
POST https://connect.mindcloud.co/v2/universal/apps/voiceShot/actions/send-per-recipient-wav-voice-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VoiceShot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceShot/actions/send-per-recipient-wav-voice-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "menuId": "string",
    "promptId": "string",
    "recipients[]": [
      {}
    ],
    "recipients[].number": "string",
    "recipients[].filename": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voiceShot/actions/send-per-recipient-wav-voice-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "menuId": "string",
      "promptId": "string",
      "recipients[]": [{}],
      "recipients[].number": "string",
      "recipients[].filename": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `menuId` | string | yes | VoiceShot campaign identifier. |
| `callerId` | string | no | Optional default caller ID when a recipient does not provide one. |
| `promptId` | string | yes | Prompt identifier inside the VoiceShot campaign. |
| `recipients[]` | array<object> | yes | Recipient list with per-recipient WAV prompts. |
| `recipients[].number` | string | yes | Destination phone number. |
| `recipients[].filename` | string | yes | Previously uploaded WAV file to play for this recipient. |
| `recipients[].callId` | string | no | Optional client-defined call identifier. |
| `recipients[].callerId` | string | no | Optional caller ID override. |
| `recipients[].countryCode` | string | no | Optional country code. |
| `recipients[].dateAndTime` | string | no | Optional scheduled delivery time. |
| `recipients[].transferTo` | string | no | Optional transfer target for this recipient. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment": "string",
      "errorId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | string | VoiceShot response comment or error message. |
| `errorId` | string | VoiceShot response error code. 0 means ok. |

## Native endpoint

Through the native VoiceShot API, this operation is `POST /ivrapi.asp` (base URL `https://api.voiceshot.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-per-recipient-wav-voice-batch.md) for the provider-specific parameters and requirements.

