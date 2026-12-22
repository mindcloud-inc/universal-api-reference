# Microsoft 365 Outlook: Create Draft Message

Creates a draft message in Microsoft 365 Outlook.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365Outlook/actions/create-draft-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 Outlook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Outlook/actions/create-draft-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365Outlook/actions/create-draft-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `toRecipients` | string | no | Comma-separated email addresses to add as draft recipients. Example: person@example.com, other@example.com Example: `jamie@mindcloud.co, other@mindcloud.co`. |
| `ccRecipients` | string | no | Comma-separated email addresses to CC on the draft. Example: person@example.com, other@example.com Example: `jamie@mindcloud.co, other@mindcloud.co`. |
| `subject` | string | no | The draft email subject line. Example: `MindCloud Microsoft 365 draft test`. |
| `body.content` | string | no | The draft email body content. Example: `This is a draft email created by the MindCloud Microsoft 365 Outlook app.`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `body.contentType` | list | no | The format of the draft body. Set to HTML when the body content includes HTML markup, otherwise it is sent as literal text (so HTML tags would show up as visible text). One of: `HTML`, `Text`. Default: `Text`. |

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
| `bodyPreview` | string | A text preview of the draft body. |
| `id` | string | The created draft message ID. |
| `subject` | string | The draft subject line. |
| `webLink` | string | A link to open the draft in Outlook on the web. |

## Native endpoint

Through the native Microsoft 365 Outlook API, this operation is `POST /v1.0/me/messages` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-draft-message.md) for the provider-specific parameters and requirements.

