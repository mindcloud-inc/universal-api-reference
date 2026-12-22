# Microsoft 365 Outlook: Update Draft Message

Updates an existing draft message in Microsoft 365 Outlook.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365Outlook/actions/update-draft-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 Outlook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Outlook/actions/update-draft-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageId": "AAMkAG..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365Outlook/actions/update-draft-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageId": "AAMkAG..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageId` | string | yes | The ID of the Outlook message to update. Example: `AAMkAG...`. |
| `subject` | string | no | Updated message subject. This is most useful when editing a draft message. Example: `Updated draft subject`. |
| `body.content` | string | no | Updated message body content. This is most useful when editing a draft message. Example: `Updated message body content`. |
| `toRecipients` | string | no | Comma-separated email addresses to set as the draft's recipients, replacing any existing To recipients. This is most useful when editing a draft message. Example: `jamie@mindcloud.co, other@mindcloud.co`. |
| `ccRecipients` | string | no | Comma-separated email addresses to set as the draft's CC recipients, replacing any existing CC recipients. This is most useful when editing a draft message. Example: `jamie@mindcloud.co, other@mindcloud.co`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `body.contentType` | list | no | The format of the updated body. Only set this when you are also changing the body content — leaving it unset preserves the draft's existing format. Set to HTML when the new body content includes HTML markup, otherwise it is sent as literal text (so HTML tags would show up as visible text). One of: `HTML`, `Text`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bodyPreview": "string",
      "id": "string",
      "subject": "string",
      "webLink": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bodyPreview` | string | A text preview of the message body. |
| `id` | string | The updated message ID. |
| `subject` | string | The message subject line. |
| `webLink` | string | A link to open the message in Outlook on the web. |

## Native endpoint

Through the native Microsoft 365 Outlook API, this operation is `PATCH /v1.0/me/messages/{{messageId}}` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-draft-message.md) for the provider-specific parameters and requirements.

