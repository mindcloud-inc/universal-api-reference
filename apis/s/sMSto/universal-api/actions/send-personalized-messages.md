# SMS.to: Send Personalized Messages

Sends personalized SMS messages to multiple recipients.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSto/actions/send-personalized-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMS.to `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSto/actions/send-personalized-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messages[]": [
      {}
    ],
    "messages[].message": "string",
    "messages[].to": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSto/actions/send-personalized-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messages[]": [{}],
      "messages[].message": "string",
      "messages[].to": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messages[]` | array<object> | yes | Array of message objects with recipient phone numbers. |
| `messages[].message` | string | yes | Your message for the specified phone number. |
| `messages[].to` | string | yes | The recipient phone number. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messages[].bypassOptout` | boolean | no | True will bypass opt-outs. |
| `senderId` | string | no | The displayed value of who sent the message. |
| `callbackUrl` | string | no | A callback URL for message status updates. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignId": "string",
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignId` | string |  |
| `message` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native SMS.to API, this operation is `POST /sms/send` (base URL `https://api.sms.to`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-personalized-messages.md) for the provider-specific parameters and requirements.

