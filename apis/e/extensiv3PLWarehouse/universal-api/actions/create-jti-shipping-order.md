# Extensiv 3PL Warehouse: Create JTI Shipping Order



```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/create-jti-shipping-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv 3PL Warehouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/create-jti-shipping-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerIdentifier": {},
    "facilityIdentifier": {},
    "referenceNum": "string",
    "shipTo": {},
    "routingInfo": {},
    "orderItems[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/create-jti-shipping-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerIdentifier": {},
      "facilityIdentifier": {},
      "referenceNum": "string",
      "shipTo": {},
      "routingInfo": {},
      "orderItems[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerIdentifier` | object | yes |  |
| `facilityIdentifier` | object | yes |  |
| `referenceNum` | string | yes |  |
| `poNum` | string | no |  |
| `shipTo` | object | yes |  |
| `routingInfo` | object | yes |  |
| `billingCode` | string | no |  |
| `earliestShipDate` | string | no |  |
| `shippingNotes` | string | no |  |
| `notes` | string | no |  |
| `soldTo` | object | no |  |
| `billTo` | object | no |  |
| `orderItems[]` | array<object> | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Extensiv 3PL Warehouse API returns.

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `POST /orders` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-jti-shipping-order.md) for the provider-specific parameters and requirements.

