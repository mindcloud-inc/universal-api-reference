# Scoro: View Purchase Order

Retrieves purchase order details from Scoro.

```
POST https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-purchase-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scoro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-purchase-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-purchase-order/run', {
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
| `id` | string | no | Scoro purchase order ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "modified_date": "string",
      "purchase_order_no": "string",
      "status": "string",
      "supplier_id": 1,
      "supplier_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `modified_date` | string |  |
| `purchase_order_no` | string |  |
| `status` | string |  |
| `supplier_id` | number |  |
| `supplier_name` | string |  |

## Native endpoint

Through the native Scoro API, this operation is `POST purchaseOrders/view/:id` (base URL `{{credentials.subdomain}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-purchase-order.md) for the provider-specific parameters and requirements.

