# QWIC: Create WhatsApp Conversation

Creates a WhatsApp conversation in QWIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/qWIC/actions/create-whats-app-conversation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QWIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qWIC/actions/create-whats-app-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string",
    "to": {},
    "message": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qWIC/actions/create-whats-app-conversation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string",
      "to": {},
      "message": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | Configured WhatsApp sender number. |
| `to` | object | yes | Recipient contact object with phone and optional name/email. |
| `message` | object | yes | WhatsApp message object. QWIC docs show template payloads for this endpoint. |
| `assignee` | string | no | Optional agent email to assign the new conversation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string |  |

## Native endpoint

Through the native QWIC API, this operation is `POST /v1/conversations` (base URL `https://app.qwic.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-whats-app-conversation.md) for the provider-specific parameters and requirements.

