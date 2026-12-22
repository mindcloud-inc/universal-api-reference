# Fraser Direct: Get purchase order information



```
POST https://connect.mindcloud.co/v2/universal/apps/fraserDirect/actions/get-purchase-order-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fraser Direct `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fraserDirect/actions/get-purchase-order-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fraserDirect/actions/get-purchase-order-information/run', {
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
| `depositorOrderNumber` | string | no | Provide DepositorOrderNumber, ShipmentIdentificationNumber, or both. |
| `shipmentIdentificationNumber` | string | no | Provide DepositorOrderNumber, ShipmentIdentificationNumber, or both. If both are provided, they must match the same purchase order. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "depositorOrderNumber": "string",
      "detailList": [
        {}
      ],
      "detailReceivedList": [
        {}
      ],
      "errorList": [
        {}
      ],
      "fraserRef": "string",
      "poDate": "string",
      "priority": "string",
      "receivedDate": "string",
      "shipmentIdentificationNumber": "string",
      "status": "string",
      "success": "string",
      "totalReceivedQuantity": 1,
      "vendorNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `depositorOrderNumber` | string |  |
| `detailList` | array<object> |  |
| `detailReceivedList` | array<object> |  |
| `errorList` | array<object> |  |
| `fraserRef` | string |  |
| `poDate` | string |  |
| `priority` | string |  |
| `receivedDate` | string |  |
| `shipmentIdentificationNumber` | string |  |
| `status` | string |  |
| `success` | string |  |
| `totalReceivedQuantity` | number |  |
| `vendorNumber` | string |  |

## Native endpoint

Through the native Fraser Direct API, this operation is `GET /GetPOInformation` (base URL `{{credentials.baseURL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-purchase-order-information.md) for the provider-specific parameters and requirements.

