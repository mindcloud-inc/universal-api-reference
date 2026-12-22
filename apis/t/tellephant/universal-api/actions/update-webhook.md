# Tellephant: Update webhook

Updates a webhook configuration in Tellephant.

```
POST https://connect.mindcloud.co/v2/universal/apps/tellephant/actions/update-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tellephant `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tellephant/actions/update-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "webhookType": "delivery_response",
    "webhookEndpoint": "string",
    "webhookStatus": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tellephant/actions/update-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "webhookType": "delivery_response",
      "webhookEndpoint": "string",
      "webhookStatus": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webhookType` | list | yes | Webhook type to update: delivery_response or incoming_message. One of: `delivery_response`, `incoming_message`. |
| `webhookEndpoint` | string | yes | Webhook destination URL. |
| `webhookStatus` | boolean | yes | Whether the webhook is enabled. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": {},
      "message": "string",
      "status": true,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | object |  |
| `message` | string |  |
| `status` | boolean |  |
| `success` | boolean |  |

## Native endpoint

Through the native Tellephant API, this operation is `POST https://app.tellephant.com/api/v2/user/webhook/update` (base URL `https://api.tellephant.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-webhook.md) for the provider-specific parameters and requirements.

