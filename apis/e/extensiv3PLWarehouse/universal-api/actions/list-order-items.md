# Extensiv 3PL Warehouse: List Order Items

Retrieves order Items from Extensiv 3PL Warehouse.

```
GET https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-order-items
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Extensiv 3PL Warehouse `connectionId` ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-order-items?connectionId=$CONNECTION_ID&limit=25&offset=0&orderID=string" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  limit: '25',
  offset: '0',
  "orderID": "string"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-order-items?${params}`, {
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
| `orderID` | string | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `detail` | string | no | Optional order detail level. |
| `validateoveralloc` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customerId": 1,
      "externalId": "string",
      "orderId": 1,
      "referenceNum": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customerId` | number | Customer identifier. |
| `externalId` | string | External order identifier. |
| `orderId` | number | Extensiv order identifier. |
| `referenceNum` | string | Order reference number. |
| `status` | string | Order status. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `GET /orders/:orderID/items` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-order-items.md) for the provider-specific parameters and requirements.

