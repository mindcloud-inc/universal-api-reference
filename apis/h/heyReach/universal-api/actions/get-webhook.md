# Hey Reach: Get Webhook

Retrieves a webhook from Hey Reach.

```
POST https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/get-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hey Reach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/get-webhook/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/get-webhook/run', {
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
| `webhookId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignIds": [
        1
      ],
      "eventType": "string",
      "id": 1,
      "isActive": true,
      "webhookName": "Ava Chen",
      "webhookUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignIds` | array<number> |  |
| `eventType` | string |  |
| `id` | number |  |
| `isActive` | boolean |  |
| `webhookName` | string |  |
| `webhookUrl` | string |  |

## Native endpoint

Through the native Hey Reach API, this operation is `GET /api/public/webhooks/GetWebhookById` (base URL `https://api.heyreach.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook.md) for the provider-specific parameters and requirements.

