# SigParser: List Emails By Contact



```
POST https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/list-emails-by-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SigParser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/list-emails-by-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailAddress": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/list-emails-by-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailAddress": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailAddress` | string | yes | Contact email address to filter by. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": [
        {}
      ],
      "cc": [
        {}
      ],
      "conversationIndex": 1,
      "date": "string",
      "from": {},
      "id": "string",
      "ingestionKey": 1,
      "inReplyTo": "string",
      "internetMessageid": "string",
      "mailboxinstance": {},
      "references": [
        "string"
      ],
      "subject": "string",
      "to": [
        {}
      ],
      "type": "string",
      "virtualConversationid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachments` | array<object> | Email attachments. |
| `cc` | array<object> | Recipients in the CC field. |
| `conversationIndex` | number | Zero-based position in the conversation. |
| `date` | string | Email date and time. |
| `from` | object | Sender details. |
| `id` | string | SigParser email record ID. |
| `ingestionKey` | number | Ingestion watermark for incremental syncs. |
| `inReplyTo` | string | Reply-to message ID. |
| `internetMessageid` | string | MIME Message-ID value when present. |
| `mailboxinstance` | object | Mailbox instance metadata. |
| `references` | array<string> | Referenced message IDs in the thread. |
| `subject` | string | Email subject line. |
| `to` | array<object> | Recipients in the To field. |
| `type` | string | Email type such as inbound, outbound, or internal. |
| `virtualConversationid` | string | Derived conversation ID. |

## Native endpoint

Through the native SigParser API, this operation is `GET /api/Emails/Distinct` (base URL `https://ipaas.sigparser.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-emails-by-contact.md) for the provider-specific parameters and requirements.

