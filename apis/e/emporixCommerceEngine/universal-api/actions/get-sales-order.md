# Emporix Commerce Engine: Get Sales Order

Retrieves a sales order from Emporix Commerce Engine.

```
POST https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/get-sales-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Emporix Commerce Engine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/get-sales-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/get-sales-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | string | yes | The unique ID of the sales order. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calculatedPrice": {},
      "cartId": "string",
      "countryCode": "string",
      "currency": "string",
      "customer": {},
      "entries": [
        {}
      ],
      "id": "string",
      "metadata": {},
      "orderType": "string",
      "quoteId": "string",
      "siteCode": "string",
      "status": "string",
      "subTotalPrice": 1,
      "totalAuthorizedAmount": 1,
      "totalPrice": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calculatedPrice` | object |  |
| `cartId` | string |  |
| `countryCode` | string |  |
| `currency` | string |  |
| `customer` | object |  |
| `entries` | array<object> |  |
| `id` | string |  |
| `metadata` | object |  |
| `orderType` | string |  |
| `quoteId` | string |  |
| `siteCode` | string |  |
| `status` | string |  |
| `subTotalPrice` | number |  |
| `totalAuthorizedAmount` | number |  |
| `totalPrice` | number |  |

## Native endpoint

Through the native Emporix Commerce Engine API, this operation is `GET /order-v2/{{credentials.tenantId}}/salesorders/:orderId` (base URL `https://api.emporix.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sales-order.md) for the provider-specific parameters and requirements.

