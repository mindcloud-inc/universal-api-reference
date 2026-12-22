# TimelinesAI: Update Webhook

Updates an existing webhook subscription in TimelinesAI.

```
POST https://connect.mindcloud.co/v2/universal/apps/timelinesAI/actions/update-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TimelinesAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timelinesAI/actions/update-webhook/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timelinesAI/actions/update-webhook/run', {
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
| `webhookId` | string | yes | ID of the webhook in TimelinesAI. |
| `eventType` | string | no | Webhook event type to subscribe to. |
| `enabled` | boolean | no | Enable or disable the webhook. |
| `url` | string | no | Destination URL for webhook deliveries. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "enabled": true,
        "errorsCounter": 1,
        "eventType": "string",
        "id": 1,
        "url": "https://example.com"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.enabled` | boolean |  |
| `data.errorsCounter` | number |  |
| `data.eventType` | string |  |
| `data.id` | number |  |
| `data.url` | string |  |
| `status` | string |  |

## Native endpoint

Through the native TimelinesAI API, this operation is `PUT /webhooks/{webhook_id}` (base URL `https://app.timelines.ai/integrations/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-webhook.md) for the provider-specific parameters and requirements.

