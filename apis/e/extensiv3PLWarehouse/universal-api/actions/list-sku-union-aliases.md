# Extensiv 3PL Warehouse: List SKU Union Aliases

Retrieves SKU union aliases for a customer from Extensiv 3PL Warehouse.

```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/list-sku-union-aliases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv 3PL Warehouse `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/list-sku-union-aliases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/list-sku-union-aliases/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": 1
    },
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
| `customerId` | number | yes | Extensiv customer identifier. |
| `contains` | string | no | Optional substring used to narrow SKU aliases. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alias": "string",
      "itemId": 1,
      "sku": "string",
      "totalResults": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | string | SKU alias. |
| `itemId` | number | Related item identifier. |
| `sku` | string | Primary SKU. |
| `totalResults` | number | Total result count. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `GET /customers/{customer_id}/skusunionaliases` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-sku-union-aliases.md) for the provider-specific parameters and requirements.

