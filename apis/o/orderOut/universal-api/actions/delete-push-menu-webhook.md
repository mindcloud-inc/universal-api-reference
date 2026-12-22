# OrderOut: Delete Push Menu Webhook

Deletes a push menu webhook from OrderOut.

```
POST https://connect.mindcloud.co/v2/universal/apps/orderOut/actions/delete-push-menu-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OrderOut `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orderOut/actions/delete-push-menu-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deliveryServiceType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orderOut/actions/delete-push-menu-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deliveryServiceType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deliveryServiceType` | string | yes | Delivery service type |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native OrderOut API returns.

## Native endpoint

Through the native OrderOut API, this operation is `DELETE /api/webhooks/push_menu/:delivery_service_type` (base URL `https://api.orderout.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-push-menu-webhook.md) for the provider-specific parameters and requirements.

