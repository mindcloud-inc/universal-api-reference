# Extensiv 3PL Warehouse: Import Items

Creates an item import job for a customer in Extensiv 3PL Warehouse.

```
POST https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/import-items
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Extensiv 3PL Warehouse `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/import-items" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "$CONNECTION_ID",
  "customerId": 1
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/import-items', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    "customerId": 1
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as JSON body fields ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes | Extensiv customer identifier. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `isImperial` | boolean | no | Whether imported item dimensions and weights use imperial units. |
| `validateOnly` | boolean | no | Validate the import without committing item changes. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "message": "string",
      "sku": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Import job or result identifier. |
| `message` | string | Import result message. |
| `sku` | string | Imported item SKU. |
| `status` | string | Import status. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `POST /customers/{customer_id}/itemimporter` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/import-items.md) for the provider-specific parameters and requirements.

