# Google Mail: Send Email

Sends a Gmail message.

```
POST https://connect.mindcloud.co/v2/universal/apps/gmail/actions/send-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Mail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gmail/actions/send-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "to": "alice@example.com, bob@example.com",
    "subject": "Quick update",
    "attachments[].filename": "Ava Chen",
    "attachments[].data": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gmail/actions/send-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "to": "alice@example.com, bob@example.com",
      "subject": "Quick update",
      "attachments[].filename": "Ava Chen",
      "attachments[].data": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `to` | string | yes | Recipient email address. Use a comma-separated list for multiple recipients. Example: `alice@example.com, bob@example.com`. |
| `subject` | string | yes | Email subject line. Example: `Quick update`. |
| `bodyText` | string | no | Plain-text alternative to Body HTML. Email clients select the supported representation when both are provided. Example: `Hello,  Just following up...`. |
| `attachments[].contentId` | string | no | Optional MIME Content-ID without angle brackets or the cid: prefix. Must match the image reference in Body HTML, for example logo@mindcloud.co for src="cid:logo@mindcloud.co". Enable Inline to display the image in the body. |
| `bodyHtml` | string | no | HTML email body. Map htmlContent from Get Email to retain the original markup. Example: `<p>Hello from MindCloud</p>`. |
| `attachmentFile` | file | no | Optional single attachment file to include with the email. |
| `attachments[].inline` | boolean | no | Display this attachment inside Body HTML using its matching cid: reference. Requires Content-ID and Body HTML. When Content-ID is empty, the file remains a normal attachment. |
| `cc` | string | no | Optional CC recipients. Use a comma-separated list. Example: `manager@example.com`. |
| `bcc` | string | no | Optional BCC recipients. Use a comma-separated list. Example: `audit@example.com`. |
| `from` | string | no | Optional sender header. Must be permitted by Gmail account configuration. Example: `me@example.com`. |
| `replyTo` | string | no | Optional Reply-To address. Example: `replyto@example.com`. |
| `threadId` | string | no | Optional Gmail thread ID to reply in an existing thread. Example: `19c7cd447accadc2`. |
| `attachments[]` | array<object> | no | Add one item per attachment. Each item contains Filename, MIME Type, and Base64 Data. For Gmail attachments, use the data returned by Get Email Attachment. |
| `attachments[].filename` | string | yes |  |
| `attachments[].mimeType` | string | no | Defaults to application/octet-stream. |
| `attachments[].data` | string | yes | File content encoded as base64 or base64url. Accepts the data returned by Get Email Attachment; do not supply a URL or an attachment ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `attachmentFilename` | string | no | Optional attachment filename override. Defaults to the uploaded file name when available. |
| `attachmentMimeType` | string | no | Optional attachment MIME type override. Defaults to application/octet-stream when unknown. |
| `rawBase64` | string | no | Optional override. Provide a fully formed RFC 2822 MIME message encoded with base64url; this is sent directly as Message.raw. Example: `RnJvbTogbWUuLi4NClRvOiBqYW5lQGV4YW1wbGUuY29tLi4u`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "labelIds": [
        "string"
      ],
      "threadId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `labelIds[]` | string |  |
| `threadId` | string |  |

## Native endpoint

Through the native Google Mail API, this operation is `POST /messages/send` (base URL `https://gmail.googleapis.com/gmail/v1/users/:userId`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-email.md) for the provider-specific parameters and requirements.

