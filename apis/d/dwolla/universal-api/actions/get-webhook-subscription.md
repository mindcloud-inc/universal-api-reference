# Dwolla: Get Webhook Subscription

Retrieves a webhook subscription from Dwolla.

```
POST https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/get-webhook-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dwolla `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/get-webhook-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dwolla/actions/get-webhook-subscription/run', {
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
| `id` | string | no | Dwolla webhook subscription ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {},
      "created": "string",
      "id": "string",
      "paused": true,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links` | object | HAL links for related webhook resources. |
| `created` | string | Webhook-subscription creation timestamp. |
| `id` | string | Dwolla webhook-subscription identifier. |
| `paused` | boolean | Whether delivery is paused. |
| `url` | string | Webhook delivery URL. |

## Native endpoint

Through the native Dwolla API, this operation is `GET /webhook-subscriptions/[:id]` (base URL `https://api-sandbox.dwolla.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook-subscription.md) for the provider-specific parameters and requirements.

