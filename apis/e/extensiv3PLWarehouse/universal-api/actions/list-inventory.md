# Extensiv 3PL Warehouse: List Inventory

Retrieves inventory from Extensiv 3PL Warehouse.

```
GET https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-inventory
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Extensiv 3PL Warehouse `connectionId` ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-inventory?connectionId=$CONNECTION_ID&limit=25&offset=0" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  limit: '25',
  offset: '0'
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-inventory?${params}`, {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rql` | string | no | Optional Extensiv RQL expression for server-side filtering. |
| `senameorvaluecontains` | string | no | Optional serial/name/value substring filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "available": 1,
      "facilityId": 1,
      "itemId": 1,
      "onHand": 1,
      "sku": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | number | Available inventory quantity. |
| `facilityId` | number | Facility identifier. |
| `itemId` | number | Inventory item identifier. |
| `onHand` | number | On-hand inventory quantity. |
| `sku` | string | Inventory SKU. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `GET /inventory` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-inventory.md) for the provider-specific parameters and requirements.

