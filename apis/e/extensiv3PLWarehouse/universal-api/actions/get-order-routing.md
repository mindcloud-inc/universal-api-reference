# Extensiv 3PL Warehouse: Get Order Routing

Retrieves routing details for an order from Extensiv 3PL Warehouse.

```
GET https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-order-routing
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Extensiv 3PL Warehouse `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-order-routing?connectionId=$CONNECTION_ID&orderId=1" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "orderId": "1"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-order-routing?${params}`, {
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
      "billOfLading": "string",
      "carrier": "string",
      "mode": "string",
      "scacCode": "string",
      "trackingNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billOfLading` | string | Bill of lading. |
| `carrier` | string | Routing carrier. |
| `mode` | string | Shipping mode. |
| `scacCode` | string | Carrier SCAC code. |
| `trackingNumber` | string | Tracking number. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `GET /orders/:order_id/routing` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-routing.md) for the provider-specific parameters and requirements.

