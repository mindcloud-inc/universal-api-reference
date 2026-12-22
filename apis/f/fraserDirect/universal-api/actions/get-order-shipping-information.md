# Fraser Direct: Get order shipping information



```
POST https://connect.mindcloud.co/v2/universal/apps/fraserDirect/actions/get-order-shipping-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fraser Direct `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fraserDirect/actions/get-order-shipping-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fraserDirect/actions/get-order-shipping-information/run', {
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
| `orderNumber` | string | no | Provide OrderNumber, PO, or both. |
| `po` | string | no | Provide OrderNumber, PO, or both. If both are provided, they must match the same order. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actualCarrier": "string",
      "actualSCAC": "string",
      "detailList": [
        {}
      ],
      "errorList": [
        {}
      ],
      "fraserRef": "string",
      "orderNumber": "string",
      "po": "string",
      "shipDate": "string",
      "status": "string",
      "success": "string",
      "totalCost": 1,
      "totalShippedCartons": 1,
      "totalShippedQuantity": 1,
      "totalShippedWeight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actualCarrier` | string |  |
| `actualSCAC` | string |  |
| `detailList` | array<object> |  |
| `errorList` | array<object> |  |
| `fraserRef` | string |  |
| `orderNumber` | string |  |
| `po` | string |  |
| `shipDate` | string |  |
| `status` | string |  |
| `success` | string |  |
| `totalCost` | number |  |
| `totalShippedCartons` | number |  |
| `totalShippedQuantity` | number |  |
| `totalShippedWeight` | number |  |

## Native endpoint

Through the native Fraser Direct API, this operation is `GET /GetOrderShippingInformation` (base URL `{{credentials.baseURL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-shipping-information.md) for the provider-specific parameters and requirements.

