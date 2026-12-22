# Lightspeed Retail POS (X-Series): Update Webhook

Updates an existing webhook in Lightspeed Retail POS (X-Series).

```
POST https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/update-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lightspeed Retail POS (X-Series) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/update-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "webhookId": "string",
    "url": "https://example.com",
    "type": "string",
    "active": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/update-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "webhookId": "string",
      "url": "https://example.com",
      "type": "string",
      "active": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webhookId` | string | yes | The webhook ID to update |
| `url` | string | yes | Updated webhook URL |
| `type` | string | yes | Webhook event type |
| `active` | boolean | yes | Whether the webhook is active |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": "string",
      "id": "string",
      "retailerId": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | string |  |
| `id` | string |  |
| `retailerId` | string |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Lightspeed Retail POS (X-Series) API, this operation is `PUT /api/2.0/webhooks/:webhookId` (base URL `https://{{credentials.authorizeRequest.domain_prefix}}.retail.lightspeed.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-webhook.md) for the provider-specific parameters and requirements.

