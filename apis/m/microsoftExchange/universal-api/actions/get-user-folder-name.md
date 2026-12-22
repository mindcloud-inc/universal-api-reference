# Microsoft Exchange: Get User Folder Name

Finds messages in a user's mailbox.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftExchange/actions/get-user-folder-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Exchange `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftExchange/actions/get-user-folder-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userIdOrPrincipalName": "user@company.com or Entra user id",
    "parentFolderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftExchange/actions/get-user-folder-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userIdOrPrincipalName": "user@company.com or Entra user id",
      "parentFolderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userIdOrPrincipalName` | string | yes | The Microsoft Graph user id or userPrincipalName for the mailbox whose folder messages should be listed. Use the Entra user id when the mail address differs from the userPrincipalName. Example: `user@company.com or Entra user id`. |
| `top` | number | no | Maximum number of messages to return. Default: `10`. |
| `parentFolderId` | string | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated Microsoft Graph message fields to return. Default: `id,subject,receivedDateTime,sentDateTime,bodyPreview,hasAttachments,importance,isRead,from,sender,toRecipients,ccRecipients,bccRecipients,webLink`. |
| `filter` | string | no | Optional Microsoft Graph OData filter expression. |
| `$count` | string | no | Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": [
        {
          "contentType": "string",
          "id": "string",
          "isInline": true,
          "name": "Ava Chen"
        }
      ],
      "bccRecipients": [
        {
          "emailAddress": {
            "address": "ava@example.com",
            "name": "ava@example.com"
          }
        }
      ],
      "bodyPreview": "string",
      "ccRecipients": [
        {
          "emailAddress": {
            "address": "ava@example.com",
            "name": "ava@example.com"
          }
        }
      ],
      "from": {
        "emailAddress": {
          "address": "ava@example.com",
          "name": "ava@example.com"
        }
      },
      "hasAttachments": true,
      "id": "string",
      "importance": "string",
      "isRead": true,
      "receivedDateTime": "2026-05-07T12:00:00.000Z",
      "sender": {
        "emailAddress": {
          "address": "ava@example.com",
          "name": "ava@example.com"
        }
      },
      "sentDateTime": "2026-05-07T12:00:00.000Z",
      "subject": "string",
      "toRecipients": [
        {
          "emailAddress": {
            "address": "ava@example.com",
            "name": "ava@example.com"
          }
        }
      ],
      "webLink": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachments[].contentType` | string | The attachment content type. |
| `attachments[].id` | string | The attachment ID. |
| `attachments[].isInline` | boolean | Whether the attachment is inline content, such as an embedded image. |
| `attachments[].name` | string | The attachment file name or inline content name. |
| `bccRecipients[].emailAddress.address` | string | The email address of a Bcc recipient. |
| `bccRecipients[].emailAddress.name` | string | The display name of a Bcc recipient. |
| `bodyPreview` | string | A text preview of the message body. |
| `ccRecipients[].emailAddress.address` | string | The email address of a Cc recipient. |
| `ccRecipients[].emailAddress.name` | string | The display name of a Cc recipient. |
| `from.emailAddress.address` | string | The sender email address. |
| `from.emailAddress.name` | string | The display name of the sender. |
| `hasAttachments` | boolean | Whether the message has non-inline attachments according to Microsoft Graph. Inline-only attachments can still appear in attachments[]. |
| `id` | string | The Microsoft Graph message ID. |
| `importance` | string | The message importance level. |
| `isRead` | boolean | Whether the message has been read. |
| `receivedDateTime` | date | When the message was received. |
| `sender.emailAddress.address` | string | The sending account email address. |
| `sender.emailAddress.name` | string | The display name of the sending account. |
| `sentDateTime` | date | When the message was sent. |
| `subject` | string | The message subject line. |
| `toRecipients[].emailAddress.address` | string | The email address of a To recipient. |
| `toRecipients[].emailAddress.name` | string | The display name of a To recipient. |
| `webLink` | string | A link to open the message in Outlook on the web. |

## Native endpoint

Through the native Microsoft Exchange API, this operation is `GET https://graph.microsoft.com/v1.0/users/:userIdOrPrincipalName/mailFolders/:parentFolderId` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-folder-name.md) for the provider-specific parameters and requirements.

