# MailSlurp Email Plugin: Update Inbox

Updates an existing inbox in MailSlurp.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailSlurpEmailPlugin/actions/update-inbox/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailSlurp Email Plugin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailSlurpEmailPlugin/actions/update-inbox/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailSlurpEmailPlugin/actions/update-inbox/run', {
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
| `inboxId` | string | no | The MailSlurp inbox ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "description": "string",
      "emailAddress": "ava@example.com",
      "expiresAt": "string",
      "favourite": true,
      "id": "string",
      "inboxType": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `description` | string |  |
| `emailAddress` | string |  |
| `expiresAt` | string |  |
| `favourite` | boolean |  |
| `id` | string |  |
| `inboxType` | string |  |
| `name` | string |  |

## Native endpoint

Through the native MailSlurp Email Plugin API, this operation is `PATCH /inboxes/:inboxId` (base URL `https://api.mailslurp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-inbox.md) for the provider-specific parameters and requirements.

