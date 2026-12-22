# Sozuri (Kenya) SMS: Send WhatsApp Reply Text Message

Sends a WhatsApp reply text message through Sozuri.

```
POST https://connect.mindcloud.co/v2/universal/apps/sozuriKenyaSMS/actions/send-whats-app-reply-text-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sozuri (Kenya) SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sozuriKenyaSMS/actions/send-whats-app-reply-text-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string",
    "context": {},
    "to": "string",
    "text": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sozuriKenyaSMS/actions/send-whats-app-reply-text-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string",
      "context": {},
      "to": "string",
      "text": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | The WhatsApp business phone number or sender configured in your Sozuri project. |
| `campaign` | string | no | The campaign name for this message. |
| `context` | object | yes | The WhatsApp reply context object containing the previous message_id. |
| `to` | string | yes | The recipient phone number. |
| `text` | object | yes | The WhatsApp text payload object, including the message body and optional preview_url flag. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "messageData": {},
      "recipients": [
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
| `messageData` | object | The response metadata for the accepted WhatsApp send request. |
| `recipients` | array<object> | The list of recipients included in the request with acceptance status details. |

## Native endpoint

Through the native Sozuri (Kenya) SMS API, this operation is `POST /messaging` (base URL `https://sozuri.net/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-whats-app-reply-text-message.md) for the provider-specific parameters and requirements.

