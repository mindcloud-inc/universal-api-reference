# Printify: Calculate Order Shipping

Calculates order shipping in Printify.

```
POST https://connect.mindcloud.co/v2/universal/apps/printify/actions/calculate-order-shipping/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Printify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printify/actions/calculate-order-shipping/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address_to": {},
    "line_items": {},
    "shop_id": "27141936"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printify/actions/calculate-order-shipping/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address_to": {},
      "line_items": {},
      "shop_id": "27141936"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address_to` | object | yes | Recipient address for shipping calculation. |
| `line_items` | list<object> | yes | Order line items for shipping calculation. |
| `shop_id` | number | yes | Printify shop id. Default: `27141936`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "economy": 1,
      "express": 1,
      "printifyExpress": 1,
      "priority": 1,
      "standard": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `economy` | number |  |
| `express` | number |  |
| `printifyExpress` | number |  |
| `priority` | number |  |
| `standard` | number |  |

## Native endpoint

Through the native Printify API, this operation is `POST /shops/:shop_id/orders/shipping.json` (base URL `https://api.printify.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/calculate-order-shipping.md) for the provider-specific parameters and requirements.

