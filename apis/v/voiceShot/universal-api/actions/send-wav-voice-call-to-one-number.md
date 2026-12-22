# VoiceShot: Send WAV Voice Call To One Number

Creates a WAV voice call in VoiceShot.

```
POST https://connect.mindcloud.co/v2/universal/apps/voiceShot/actions/send-wav-voice-call-to-one-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VoiceShot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceShot/actions/send-wav-voice-call-to-one-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "menuId": "string",
    "callerId": "string",
    "number": "string",
    "promptId": "string",
    "filename": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voiceShot/actions/send-wav-voice-call-to-one-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "menuId": "string",
      "callerId": "string",
      "number": "string",
      "promptId": "string",
      "filename": "Ava Chen"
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
| `callerId` | string | yes | Caller ID to display for the outbound call. |
| `number` | string | yes | Destination phone number. |
| `promptId` | string | yes | Prompt identifier inside the VoiceShot campaign. |
| `filename` | string | yes | Previously uploaded WAV file to play. |
| `callId` | string | no | Optional client-defined call identifier. |
| `countryCode` | string | no | Optional country code for the destination number. |
| `dateAndTime` | string | no | Optional scheduled delivery time. |
| `transferTo` | string | no | Optional phone number to transfer the recipient to. |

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

Through the native VoiceShot API, this operation is `POST /ivrapi.asp` (base URL `https://api.voiceshot.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-wav-voice-call-to-one-number.md) for the provider-specific parameters and requirements.

