# Extensiv 3PL Warehouse: List Returns

Retrieves returns from Extensiv 3PL Warehouse.

```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/list-returns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv 3PL Warehouse `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/list-returns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/list-returns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `purchaseOrderId` | number | no | Optional purchase order identifier. |
| `rql` | string | no | Optional Extensiv RQL expression for server-side filtering. |
| `detail` | string | no | Optional return detail level. |
| `itemDetail` | string | no | Optional return item detail level. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "externalId": "string",
      "poNum": "string",
      "receiverId": 1,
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
| `externalId` | string | External return identifier. |
| `poNum` | string | Related purchase order number. |
| `receiverId` | number | Return receiver identifier. |
| `referenceNum` | string | Return reference number. |
| `status` | string | Return status. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `GET /inventory/receivers` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-returns.md) for the provider-specific parameters and requirements.

