# MailerSend: Get Webhook



```
POST https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailerSend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "webhookId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "webhookId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webhookId` | string | yes | ID of the MailerSend webhook. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "domain": {},
      "editable": true,
      "enabled": true,
      "events": [
        "string"
      ],
      "id": "string",
      "name": "Ava Chen",
      "secret": "string",
      "updatedAt": "string",
      "url": "https://example.com",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | Webhook creation timestamp. |
| `domain` | object | Domain metadata linked to the webhook. |
| `editable` | boolean | Whether the webhook can be edited. |
| `enabled` | boolean | Whether the webhook is active. |
| `events` | array<string> | MailerSend event types that trigger the webhook. |
| `id` | string | MailerSend webhook ID. |
| `name` | string | Webhook display name. |
| `secret` | string | Webhook signing secret. |
| `updatedAt` | string | Webhook update timestamp. |
| `url` | string | Destination URL for the webhook. |
| `version` | number | Webhook API version. |

## Native endpoint

Through the native MailerSend API, this operation is `GET /webhooks/:webhook_id` (base URL `https://api.mailersend.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook.md) for the provider-specific parameters and requirements.

