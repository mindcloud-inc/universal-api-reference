# Microsoft 365 Outlook: Forward Message

Forwards a message from Microsoft 365 Outlook.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365Outlook/actions/forward-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 Outlook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Outlook/actions/forward-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageId": "AAMkAG...",
    "toRecipients": "jamie@mindcloud.co, other@mindcloud.co"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365Outlook/actions/forward-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageId": "AAMkAG...",
      "toRecipients": "jamie@mindcloud.co, other@mindcloud.co"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageId` | string | yes | The ID of the Outlook message to forward. Example: `AAMkAG...`. |
| `toRecipients` | string | yes | Comma-separated email addresses to forward the message to. Example: person@example.com, other@example.com Example: `jamie@mindcloud.co, other@mindcloud.co`. |
| `comment` | string | no | Optional text to include above the forwarded message. Example: `Forwarding this message from the MindCloud Microsoft 365 Outlook app.`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft 365 Outlook API returns.

## Native endpoint

Through the native Microsoft 365 Outlook API, this operation is `POST /v1.0/me/messages/{{messageId}}/forward` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/forward-message.md) for the provider-specific parameters and requirements.

