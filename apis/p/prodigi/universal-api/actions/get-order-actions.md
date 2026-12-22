# Prodigi: Get Order Actions

Retrieves available actions for a Prodigi order.

```
POST https://connect.mindcloud.co/v2/universal/apps/prodigi/actions/get-order-actions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prodigi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prodigi/actions/get-order-actions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "prodigiOrderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prodigi/actions/get-order-actions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "prodigiOrderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `prodigiOrderId` | string | yes | Prodigi order ID, such as ord_123456. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cancel": {},
      "changeMetaData": {},
      "changeRecipientDetails": {},
      "changeShippingMethod": {},
      "outcome": "string",
      "traceParent": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cancel` | object | Cancel action availability and details. |
| `changeMetaData` | object | Metadata update action availability and details. |
| `changeRecipientDetails` | object | Recipient update action availability and details. |
| `changeShippingMethod` | object | Shipping-method update action availability and details. |
| `outcome` | string | Actions lookup outcome. |
| `traceParent` | string | Prodigi trace identifier. |

## Native endpoint

Through the native Prodigi API, this operation is `GET /orders/[:prodigiOrderId]/actions` (base URL `https://api.prodigi.com/v4.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-actions.md) for the provider-specific parameters and requirements.

