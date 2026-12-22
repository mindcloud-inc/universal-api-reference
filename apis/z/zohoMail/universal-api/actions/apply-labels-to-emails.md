# Zoho Mail: Apply Labels To Emails

Applies labels to emails in Zoho Mail.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoMail/actions/apply-labels-to-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Mail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoMail/actions/apply-labels-to-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string",
    "labelId[]": "31321431, 222667888"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoMail/actions/apply-labels-to-emails/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string",
      "labelId[]": "31321431, 222667888"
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
| `messageId[]` | array<string> | no | One or more message IDs to apply labels to. Example: `11000000004001`. |
| `labelId[]` | array<string> | yes | One or more label IDs to apply to the selected emails. Example: `31321431, 222667888`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `threadId[]` | array<string> | no | One or more thread IDs to apply labels to instead of specific message IDs. Example: `11000000004001`. |
| `isFolderSpecific` | boolean | no | Whether this label update should be restricted to a specific folder. |
| `folderId` | string | no | Folder ID used when Folder Specific is true. Example: `12345`. |
| `isArchive` | boolean | no | Whether archived emails should also be included in this label action. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "description": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | Zoho Mail status code for the label update request. |
| `description` | string | Zoho Mail status description for the label update request. |

## Native endpoint

Through the native Zoho Mail API, this operation is `PUT /accounts/:accountId/updatemessage` (base URL `https://mail.zoho.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/apply-labels-to-emails.md) for the provider-specific parameters and requirements.

