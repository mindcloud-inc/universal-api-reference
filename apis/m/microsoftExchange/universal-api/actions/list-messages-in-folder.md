# Microsoft Exchange: List Messages in Folder

Finds messages in a mail folder in Microsoft Exchange.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftExchange/actions/list-messages-in-folder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Exchange `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftExchange/actions/list-messages-in-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mailFolderId": "inbox"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftExchange/actions/list-messages-in-folder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mailFolderId": "inbox"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mailFolderId` | string | yes | The mail folder ID or a well-known folder name such as inbox or archive. Example: `inbox`. |
| `top` | number | no | Maximum number of messages to return. Default: `10`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `expand` | string | no | OData expand expression for returning attachment metadata, including inline attachment flags. Default: `attachments($select=id,name,contentType,contentId,isInline)`. |

## Response

```json
{
  "success": true,
  "data": [
    {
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
| `bccRecipients[].emailAddress.address` | string | The email address of a Bcc recipient. |
| `bccRecipients[].emailAddress.name` | string | The display name of a Bcc recipient. |
| `bodyPreview` | string | A text preview of the message body. |
| `ccRecipients[].emailAddress.address` | string | The email address of a Cc recipient. |
| `ccRecipients[].emailAddress.name` | string | The display name of a Cc recipient. |
| `from.emailAddress.address` | string | The sender email address. |
| `from.emailAddress.name` | string | The display name of the sender. |
| `hasAttachments` | boolean | Whether the message has attachments. |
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

Through the native Microsoft Exchange API, this operation is `GET /v1.0/me/mailFolders/{{mailFolderId}}/messages` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-messages-in-folder.md) for the provider-specific parameters and requirements.

