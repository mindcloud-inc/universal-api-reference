# Zoho Mail: Download Attachment

Retrieves attachment content from Zoho Mail.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoMail/actions/download-attachment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Mail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoMail/actions/download-attachment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string",
    "folderId": "3048445000000008014",
    "messageId": "1773241114744157000",
    "attachmentId": "3048445000000009001"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoMail/actions/download-attachment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string",
      "folderId": "3048445000000008014",
      "messageId": "1773241114744157000",
      "attachmentId": "3048445000000009001"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | list<string> | yes | Zoho Mail account ID. |
| `folderId` | string | yes | Folder ID containing the email. Example: `3048445000000008014`. |
| `messageId` | string | yes | Message ID of the email. Example: `1773241114744157000`. |
| `attachmentId` | string | yes | Attachment ID to download. Example: `3048445000000009001`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | Attachment byte values returned from Zoho Mail. |
| `type` | string | Raw binary payload wrapper type from the runtime response. |

## Native endpoint

Through the native Zoho Mail API, this operation is `GET /accounts/:accountId/folders/:folderId/messages/:messageId/attachments/:attachmentId` (base URL `https://mail.zoho.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-attachment.md) for the provider-specific parameters and requirements.

