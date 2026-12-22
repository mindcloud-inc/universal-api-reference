# WeSupply: Lookup Order By Order ID

Retrieves an order from WeSupply by order ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/lookup-order-by-order-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeSupply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/lookup-order-by-order-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/lookup-order-by-order-id/run', {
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
| `orderId` | string | no | The platform order ID to look up in WeSupply. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CustomerEmail": "ava@example.com",
      "OrderAmountTotal": 1,
      "OrderExternalOrderID": "string",
      "OrderID": "string",
      "OrderStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CustomerEmail` | string | Customer email when present in the order payload. |
| `OrderAmountTotal` | number |  |
| `OrderExternalOrderID` | string |  |
| `OrderID` | string |  |
| `OrderStatus` | string |  |

## Native endpoint

Through the native WeSupply API, this operation is `GET /orders/lookup` (base URL `https://{{credentials.subdomain}}.labs.wesupply.xyz/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-order-by-order-id.md) for the provider-specific parameters and requirements.

