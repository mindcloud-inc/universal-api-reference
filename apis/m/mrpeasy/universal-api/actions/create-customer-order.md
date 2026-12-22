# MRPeasy: Create Customer Order

Creates a new customer order in MRPeasy.

```
POST https://connect.mindcloud.co/v2/universal/apps/mrpeasy/actions/create-customer-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MRPeasy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mrpeasy/actions/create-customer-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1,
    "products": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mrpeasy/actions/create-customer-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": 1,
      "products": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes | MRPeasy customer ID for the order. |
| `reference` | string | no | Optional customer order reference. |
| `products` | array<object> | yes | Array of MRPeasy order line objects, for example [{"article_id":1,"quantity":1,"item_price_cur":10}]. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MRPeasy API returns.

## Native endpoint

Through the native MRPeasy API, this operation is `POST /customer-orders` (base URL `https://api.mrpeasy.com/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-customer-order.md) for the provider-specific parameters and requirements.

