# Extensiv 3PL Warehouse: List SKU Union Aliases

Retrieves SKU union aliases for a customer from Extensiv 3PL Warehouse.

```
GET https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-sku-union-aliases
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Extensiv 3PL Warehouse `connectionId` ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-sku-union-aliases?connectionId=$CONNECTION_ID&limit=25&offset=0&customerId=1" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  limit: '25',
  offset: '0',
  "customerId": "1"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-sku-union-aliases?${params}`, {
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

