# Authkey: Send Voice With SMS Fallback

Sends a voice call with SMS fallback through Authkey.

```
POST https://connect.mindcloud.co/v2/universal/apps/authkey/actions/send-voice-with-sms-fallback/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Authkey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/authkey/actions/send-voice-with-sms-fallback/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mobile": "9999999999",
    "countryCode": "91",
    "voice": "Hello, your OTP is 1234",
    "sender": "SENDERID",
    "fallbackSms": "Hello, your OTP is 1234"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/authkey/actions/send-voice-with-sms-fallback/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mobile": "9999999999",
      "countryCode": "91",
      "voice": "Hello, your OTP is 1234",
      "sender": "SENDERID",
      "fallbackSms": "Hello, your OTP is 1234"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mobile` | string | yes | Recipient mobile number. Example: `9999999999`. |
| `countryCode` | string | yes | Recipient country dialing code. Example: `91`. |
| `voice` | string | yes | Voice message text to read during the call. Example: `Hello, your OTP is 1234`. |
| `sender` | string | yes | Sender ID for the fallback SMS request. Example: `SENDERID`. |
| `fallbackSms` | string | yes | Fallback SMS content if the voice call fails. Example: `Hello, your OTP is 1234`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Authkey API returns.

## Native endpoint

Through the native Authkey API, this operation is `GET https://api.authkey.io/request` (base URL `https://console.authkey.io/restapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-voice-with-sms-fallback.md) for the provider-specific parameters and requirements.

