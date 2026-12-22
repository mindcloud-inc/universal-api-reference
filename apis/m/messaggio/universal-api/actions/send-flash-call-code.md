# Messaggio: Send Flash Call Code

Creates a flash call code in Messaggio.

```
POST https://connect.mindcloud.co/v2/universal/apps/messaggio/actions/send-flash-call-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Messaggio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/messaggio/actions/send-flash-call-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recipientPhone": "15551234567",
    "senderCode": "FLASHID",
    "verificationCode": "1234"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/messaggio/actions/send-flash-call-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recipientPhone": "15551234567",
      "senderCode": "FLASHID",
      "verificationCode": "1234"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recipientPhone` | string | yes | Recipient phone number in international format without a plus sign. Example: `15551234567`. |
| `senderCode` | string | yes | Flash Call sender code from the Messaggio project. Example: `FLASHID`. |
| `verificationCode` | string | yes | Four-digit numeric code to deliver through Flash Call. Example: `1234`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accepted_at": "string",
      "messages": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accepted_at` | string | Timestamp when Messaggio accepted the send request. |
| `messages` | array<object> | Per-recipient send results returned by Messaggio, including recipient, message_id, or error. |

## Native endpoint

Through the native Messaggio API, this operation is `POST /send` (base URL `https://msg.messaggio.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-flash-call-code.md) for the provider-specific parameters and requirements.

