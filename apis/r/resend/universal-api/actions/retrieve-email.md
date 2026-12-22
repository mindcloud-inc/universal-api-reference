# Resend: Retrieve Email

Retrieves an email from Resend.

```
POST https://connect.mindcloud.co/v2/universal/apps/resend/actions/retrieve-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Resend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/resend/actions/retrieve-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/resend/actions/retrieve-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Email identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bcc": [
        "string"
      ],
      "cc": [
        "string"
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "from": "string",
      "html": "string",
      "id": "string",
      "lastEvent": "string",
      "object": "string",
      "replyTo": [
        "string"
      ],
      "scheduledAt": "2026-05-07T12:00:00.000Z",
      "subject": "string",
      "tags": [
        {}
      ],
      "text": "string",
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
| `bcc` | array<string> | Blind carbon copy recipients. |
| `cc` | array<string> | Carbon copy recipients. |
| `createdAt` | date | When the email was created. |
| `from` | string | Sender email address. |
| `html` | string | HTML body of the email. |
| `id` | string | Email identifier. |
| `lastEvent` | string | Latest delivery lifecycle event. |
| `object` | string | Object type identifier. |
| `replyTo` | array<string> | Reply-to email addresses. |
| `scheduledAt` | date | Scheduled send time, when present. |
| `subject` | string | Email subject. |
| `tags` | array<object> | Email tags. |
| `text` | string | Plain-text body of the email. |
| `to` | array<string> | Recipient email addresses. |

## Native endpoint

Through the native Resend API, this operation is `GET /emails/:id` (base URL `https://api.resend.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-email.md) for the provider-specific parameters and requirements.

