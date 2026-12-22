# Sozuri (Kenya) SMS: Send WhatsApp Interactive Reply Buttons Message

Sends WhatsApp reply buttons through Sozuri.

```
POST https://connect.mindcloud.co/v2/universal/apps/sozuriKenyaSMS/actions/send-whats-app-interactive-reply-buttons-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sozuri (Kenya) SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sozuriKenyaSMS/actions/send-whats-app-interactive-reply-buttons-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string",
    "to": "string",
    "interactive": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sozuriKenyaSMS/actions/send-whats-app-interactive-reply-buttons-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string",
      "to": "string",
      "interactive": {}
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
| `to` | string | yes | The recipient phone number. |
| `interactive` | object | yes | The WhatsApp interactive payload object for reply buttons. |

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

Through the native Sozuri (Kenya) SMS API, this operation is `POST /messaging` (base URL `https://sozuri.net/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-whats-app-interactive-reply-buttons-message.md) for the provider-specific parameters and requirements.

