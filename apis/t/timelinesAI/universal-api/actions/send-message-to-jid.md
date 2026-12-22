# TimelinesAI: Send Message to JID

Creates a WhatsApp message in TimelinesAI by JID.

```
POST https://connect.mindcloud.co/v2/universal/apps/timelinesAI/actions/send-message-to-jid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TimelinesAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timelinesAI/actions/send-message-to-jid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timelinesAI/actions/send-message-to-jid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jid` | string | yes | WhatsApp JID of the contact or group. |
| `whatsappAccountPhone` | string | no | Optional sending WhatsApp account phone number in international format. |
| `replyTo` | string | no | Message UID to reply to. |
| `text` | string | no | Plain text message to send. |
| `fileUid` | string | no | Uploaded attachment UID to send with the message. |
| `label` | string | no | Label to assign to the chat while sending the message. |
| `attachmentTemplateId` | number | no | Attachment template ID to send with the message. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "messageUid": "string"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.messageUid` | string |  |
| `status` | string |  |

## Native endpoint

Through the native TimelinesAI API, this operation is `POST /messages/to_jid` (base URL `https://app.timelines.ai/integrations/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-message-to-jid.md) for the provider-specific parameters and requirements.

