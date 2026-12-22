# SuperSend: List Webhook Deliveries

Retrieves webhook deliveries from SuperSend.

```
POST https://connect.mindcloud.co/v2/universal/apps/superSend/actions/list-webhook-deliveries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SuperSend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superSend/actions/list-webhook-deliveries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "teamId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superSend/actions/list-webhook-deliveries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "teamId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |
| `teamId` | string | yes |  |
| `status` | string | no | Allowed values: pending, delivered, failed, retrying. |
| `eventType` | string | no |  |
| `campaignId` | string | no |  |
| `search` | string | no |  |
| `limit` | number | no | Default: 50. Range: 1 to 100. |
| `offset` | number | no | Default: 0. Range: 0 to inf. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attempt_count": 1,
      "campaign": {
        "id": "string",
        "name": "Ava Chen"
      },
      "contact": {
        "email": "ava@example.com",
        "id": "string",
        "name": "Ava Chen"
      },
      "created_at": "2026-05-07T12:00:00.000Z",
      "delivered_at": "2026-05-07T12:00:00.000Z",
      "error_message": "string",
      "event_id": "string",
      "event_type": "string",
      "id": "string",
      "last_attempt_at": "2026-05-07T12:00:00.000Z",
      "max_attempts": 1,
      "next_retry_at": "2026-05-07T12:00:00.000Z",
      "object": "string",
      "payload": {},
      "response_status": 1,
      "response_time_ms": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attempt_count` | number |  |
| `campaign.id` | string |  |
| `campaign.name` | string |  |
| `contact.email` | string |  |
| `contact.id` | string |  |
| `contact.name` | string |  |
| `created_at` | date |  |
| `delivered_at` | date |  |
| `error_message` | string |  |
| `event_id` | string |  |
| `event_type` | string |  |
| `id` | string |  |
| `last_attempt_at` | date |  |
| `max_attempts` | number |  |
| `next_retry_at` | date |  |
| `object` | string |  |
| `payload` | object |  |
| `response_status` | number |  |
| `response_time_ms` | number |  |
| `status` | string |  |

## Native endpoint

Through the native SuperSend API, this operation is `GET /webhooks/{id}/deliveries` (base URL `https://api.supersend.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhook-deliveries.md) for the provider-specific parameters and requirements.

