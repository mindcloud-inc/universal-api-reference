# Resend: List Received Emails

Retrieves received emails from Resend.

```
POST https://connect.mindcloud.co/v2/universal/apps/resend/actions/list-received-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Resend `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/resend/actions/list-received-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/resend/actions/list-received-emails/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": [
        {}
      ],
      "bcc": [
        "string"
      ],
      "cc": [
        "string"
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "from": "string",
      "id": "string",
      "messageId": "string",
      "replyTo": [
        "string"
      ],
      "subject": "string",
      "to": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachments` | array<object> | Attachments metadata for the received email. |
| `bcc` | array<string> | Blind carbon copy recipients, when present. |
| `cc` | array<string> | Carbon copy recipients, when present. |
| `createdAt` | date | When the email was received. |
| `from` | string | Sender email address. |
| `id` | string | Received email identifier. |
| `messageId` | string | Message identifier from email headers. |
| `replyTo` | array<string> | Reply-to email addresses, when present. |
| `subject` | string | Email subject, when present. |
| `to` | array<string> | Recipient email addresses. |

## Native endpoint

Through the native Resend API, this operation is `GET /emails/receiving` (base URL `https://api.resend.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-received-emails.md) for the provider-specific parameters and requirements.

