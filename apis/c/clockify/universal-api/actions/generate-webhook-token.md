# Clockify: Generate Webhook Token

Generates a new webhook token in Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/generate-webhook-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/generate-webhook-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "webhookId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/generate-webhook-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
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
| `workspaceId` | list<string> | yes |  |
| `webhookId` | string<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authToken": "string",
      "deliveryEnabled": true,
      "enabled": true,
      "id": "string",
      "name": "Ava Chen",
      "triggerSource": [
        [
          "string"
        ]
      ],
      "triggerSourceType": "string",
      "url": "https://example.com",
      "userId": "string",
      "webhookEvent": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authToken` | string |  |
| `deliveryEnabled` | boolean |  |
| `enabled` | boolean |  |
| `id` | string |  |
| `name` | string |  |
| `triggerSource[]` | array<string> |  |
| `triggerSourceType` | string |  |
| `url` | string |  |
| `userId` | string |  |
| `webhookEvent` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Clockify API, this operation is `PATCH workspaces/:workspaceId/webhooks/:webhookId/token` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-webhook-token.md) for the provider-specific parameters and requirements.

