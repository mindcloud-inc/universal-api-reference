# Blooio Messaging: Get Webhook

Retrieves a webhook from Blooio Messaging.

```
POST https://connect.mindcloud.co/v2/universal/apps/blooioMessaging/actions/get-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Blooio Messaging `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blooioMessaging/actions/get-webhook/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blooioMessaging/actions/get-webhook/run', {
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
| `webhookId` | string | yes | Webhook identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "api_key_name": "Ava Chen",
      "created_at": 1,
      "deprecated_at": 1,
      "failure_count": 1,
      "is_active": true,
      "last_triggered": 1,
      "scope": "string",
      "valid_until": 1,
      "webhook_id": "string",
      "webhook_type": "string",
      "webhook_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_key_name` | string |  |
| `created_at` | number |  |
| `deprecated_at` | number |  |
| `failure_count` | number |  |
| `is_active` | boolean |  |
| `last_triggered` | number |  |
| `scope` | string |  |
| `valid_until` | number |  |
| `webhook_id` | string |  |
| `webhook_type` | string |  |
| `webhook_url` | string |  |

## Native endpoint

Through the native Blooio Messaging API, this operation is `GET /webhooks/{webhookId}` (base URL `https://backend.blooio.com/v2/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook.md) for the provider-specific parameters and requirements.

