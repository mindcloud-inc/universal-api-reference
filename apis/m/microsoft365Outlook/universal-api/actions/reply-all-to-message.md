# Microsoft 365 Outlook: Reply All to Message

Replies to all recipients of a message in Microsoft 365 Outlook.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365Outlook/actions/reply-all-to-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 Outlook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Outlook/actions/reply-all-to-message/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365Outlook/actions/reply-all-to-message/run', {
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
| `messageId` | string | yes | The ID of the Outlook message to reply-all to. Example: `AAMkAG...`. |
| `comment` | string | no | Optional text to include in the reply-all. Example: `Thanks everyone - this is a reply-all test from the MindCloud Microsoft 365 Outlook app.`. |
| `toRecipients` | string | no | Optional. Comma-separated email addresses to override who the reply-all is sent to, instead of the original message's sender/replyTo/recipients. Example: person@example.com, other@example.com Example: `jamie@mindcloud.co, other@mindcloud.co`. |
| `ccRecipients` | string | no | Optional. Comma-separated email addresses to CC on the reply-all. Example: person@example.com, other@example.com Example: `jamie@mindcloud.co, other@mindcloud.co`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft 365 Outlook API returns.

## Native endpoint

Through the native Microsoft 365 Outlook API, this operation is `POST /v1.0/me/messages/{{messageId}}/replyAll` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reply-all-to-message.md) for the provider-specific parameters and requirements.

