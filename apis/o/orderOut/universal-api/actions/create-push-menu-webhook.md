# OrderOut: Create Push Menu Webhook

Creates a push menu webhook in OrderOut.

```
POST https://connect.mindcloud.co/v2/universal/apps/orderOut/actions/create-push-menu-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OrderOut `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orderOut/actions/create-push-menu-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deliveryServices": "string",
    "endpoint": "string",
    "method": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orderOut/actions/create-push-menu-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deliveryServices": "string",
      "endpoint": "string",
      "method": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `authorizationHeader` | string | no | Optional auth header |
| `deliveryServices` | string | yes | Target delivery services |
| `endpoint` | string | yes | Webhook URL |
| `method` | string | yes | Webhook method |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native OrderOut API returns.

## Native endpoint

Through the native OrderOut API, this operation is `POST /api/webhooks/push_menu` (base URL `https://api.orderout.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-push-menu-webhook.md) for the provider-specific parameters and requirements.

