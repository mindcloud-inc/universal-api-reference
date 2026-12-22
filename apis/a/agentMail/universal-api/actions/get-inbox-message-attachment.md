# Agent Mail: Get Inbox Message Attachment

Retrieves a message attachment from a specific AgentMail inbox.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentMail/actions/get-inbox-message-attachment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agent Mail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentMail/actions/get-inbox-message-attachment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "attachmentId": "string",
    "inboxId": "string",
    "messageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentMail/actions/get-inbox-message-attachment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "attachmentId": "string",
      "inboxId": "string",
      "messageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `attachmentId` | string | yes | The AgentMail attachment ID. |
| `inboxId` | string | yes | The AgentMail inbox ID. |
| `messageId` | string | yes | The AgentMail message ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachment_id": "string",
      "content_disposition": "string",
      "content_id": "string",
      "content_type": "string",
      "download_url": "https://example.com",
      "expires_at": "2026-05-07T12:00:00.000Z",
      "filename": "Ava Chen",
      "size": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachment_id` | string | ID of the attachment. |
| `content_disposition` | string | Attachment content disposition. |
| `content_id` | string | Attachment content ID. |
| `content_type` | string | Attachment content type. |
| `download_url` | string | URL to download the attachment. |
| `expires_at` | date | Download URL expiration timestamp. |
| `filename` | string | Attachment filename. |
| `size` | number | Attachment size in bytes. |

## Native endpoint

Through the native Agent Mail API, this operation is `GET /inboxes/{inbox_id}/messages/{message_id}/attachments/{attachment_id}` (base URL `https://api.agentmail.to/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inbox-message-attachment.md) for the provider-specific parameters and requirements.

