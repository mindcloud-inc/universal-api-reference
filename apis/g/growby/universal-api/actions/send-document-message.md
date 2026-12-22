# Growby: Send Document Message

Sends a document message through Growby.

```
POST https://connect.mindcloud.co/v2/universal/apps/growby/actions/send-document-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Growby `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/growby/actions/send-document-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "15551234567",
    "to": "15551234567",
    "message.link": "https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/growby/actions/send-document-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "15551234567",
      "to": "15551234567",
      "message.link": "https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | WhatsApp business phone number with country code. Example: `15551234567`. |
| `message.text` | string | no | Optional caption shown with the document. |
| `to` | string | yes | Recipient phone number with country code. Example: `15551234567`. |
| `message.link` | string | yes | Publicly accessible PDF URL. Example: `https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf`. |
| `message.filename` | string | no | Optional filename for the document. Example: `invoice.pdf`. |
| `showInInbox` | boolean | no | Whether to show the message in the Growby inbox. Default: `true`. |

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

Through the native Growby API, this operation is `POST /v3/messages` (base URL `https://api.growby.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-document-message.md) for the provider-specific parameters and requirements.

