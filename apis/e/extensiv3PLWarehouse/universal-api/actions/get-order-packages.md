# Extensiv 3PL Warehouse: Get Order Packages

Retrieves packages for an order from Extensiv 3PL Warehouse.

```
GET https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-order-packages
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Extensiv 3PL Warehouse `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-order-packages?connectionId=$CONNECTION_ID&orderId=1" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "orderId": "1"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-order-packages?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | number | yes | Extensiv order identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "height": 1,
      "length": 1,
      "packageId": 1,
      "trackingNumber": "string",
      "weight": 1,
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `height` | number | Package height. |
| `length` | number | Package length. |
| `packageId` | number | Package identifier. |
| `trackingNumber` | string | Package tracking number. |
| `weight` | number | Package weight. |
| `width` | number | Package width. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `GET /orders/:order_id/packages` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-packages.md) for the provider-specific parameters and requirements.

