# Extensiv 3PL Warehouse: Get Adjustment

Retrieves an adjustment from Extensiv 3PL Warehouse.

```
GET https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-adjustment
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Extensiv 3PL Warehouse `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-adjustment?connectionId=$CONNECTION_ID&id=1" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "id": "1"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/get-adjustment?${params}`, {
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
| `id` | number | yes | Extensiv adjustment identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customerId": 1,
      "facilityId": 1,
      "id": 1,
      "itemId": 1,
      "quantity": 1,
      "reason": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customerId` | number | Customer identifier. |
| `facilityId` | number | Facility identifier. |
| `id` | number | Inventory adjustment identifier. |
| `itemId` | number | Adjusted item identifier. |
| `quantity` | number | Adjustment quantity. |
| `reason` | string | Adjustment reason. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `GET /inventory/adjustments/{id}` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-adjustment.md) for the provider-specific parameters and requirements.

