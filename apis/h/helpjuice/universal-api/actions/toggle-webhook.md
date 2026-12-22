# Helpjuice: Toggle Webhook

Toggles a webhook in Helpjuice.

```
POST https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/toggle-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Helpjuice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/toggle-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "webhookId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/toggle-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "webhookId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webhookId` | number | yes | The Helpjuice webhook id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account_id": 1,
      "created_at": "string",
      "created_by_id": 1,
      "enabled_at": "string",
      "event": "string",
      "id": 1,
      "last_response_code": 1,
      "updated_at": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_id` | number |  |
| `created_at` | string |  |
| `created_by_id` | number |  |
| `enabled_at` | string |  |
| `event` | string |  |
| `id` | number |  |
| `last_response_code` | number | Null before a test delivery has been attempted. |
| `updated_at` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Helpjuice API, this operation is `PUT /webhooks/:id/toggle` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/toggle-webhook.md) for the provider-specific parameters and requirements.

