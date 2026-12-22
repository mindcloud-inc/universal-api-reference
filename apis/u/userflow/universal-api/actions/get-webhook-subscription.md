# Userflow: Get Webhook Subscription

Retrieves a webhook subscription from Userflow by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/userflow/actions/get-webhook-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Userflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userflow/actions/get-webhook-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "webhookSubscriptionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/userflow/actions/get-webhook-subscription/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "webhookSubscriptionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webhookSubscriptionId` | string | yes | ID of the webhook subscription. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "api_version": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "disabled": true,
      "id": "string",
      "object": "string",
      "secret": "string",
      "topics": [
        "string"
      ],
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_version` | string | API version used for the subscription. |
| `created_at` | date | Subscription creation timestamp. |
| `disabled` | boolean | Whether the subscription is disabled. |
| `id` | string | Webhook subscription ID. |
| `object` | string | Returned object type. |
| `secret` | string | Webhook secret when available. |
| `topics` | array<string> | Subscribed webhook topics. |
| `url` | string | Destination URL. |

## Native endpoint

Through the native Userflow API, this operation is `GET /webhook_subscriptions/:webhook_subscription_id` (base URL `https://api.userflow.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook-subscription.md) for the provider-specific parameters and requirements.

