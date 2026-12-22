# Agent Mail: List Webhooks

Retrieves webhooks from AgentMail for the authenticated account.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentMail/actions/list-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agent Mail `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentMail/actions/list-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentMail/actions/list-webhooks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "client_id": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "enabled": true,
      "event_types": [
        "string"
      ],
      "inbox_ids": [
        "string"
      ],
      "pod_ids": [
        "string"
      ],
      "secret": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "webhook_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `client_id` | string | Client ID of the webhook. |
| `created_at` | date | Creation timestamp. |
| `enabled` | boolean | Whether the webhook is enabled. |
| `event_types` | array<string> | Webhook event types. |
| `inbox_ids` | array<string> | Scoped inbox IDs. |
| `pod_ids` | array<string> | Scoped pod IDs. |
| `secret` | string | Webhook signature secret. |
| `updated_at` | date | Last update timestamp. |
| `url` | string | Webhook endpoint URL. |
| `webhook_id` | string | ID of the webhook. |

## Native endpoint

Through the native Agent Mail API, this operation is `GET /webhooks` (base URL `https://api.agentmail.to/v0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-webhooks.md) for the provider-specific parameters and requirements.

