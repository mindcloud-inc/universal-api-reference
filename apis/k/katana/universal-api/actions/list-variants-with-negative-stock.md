# Katana: List Variants with Negative Stock

Lists variants with negative stock in Katana.

```
POST https://connect.mindcloud.co/v2/universal/apps/katana/actions/list-variants-with-negative-stock/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Katana `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/katana/actions/list-variants-with-negative-stock/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/katana/actions/list-variants-with-negative-stock/run', {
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
| `locationId` | number | no | Filters negative stock by a valid location id |
| `variantId` | number | no | Filters negative stock by a valid variant id |
| `latestNegativeStockDateMax` | string | no | Filters negative stock by a latest negative stock date max |
| `latestNegativeStockDateMin` | string | no | Filters negative stock by a latest negative stock date min |
| `name` | string | no | Filters negative stock by a name |
| `sku` | string | no | Filters negative stock by a sku |
| `category` | string | no | Filters negative stock by a category |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "latestNegativeStockDate": "string",
      "locationId": 1,
      "name": "Ava Chen",
      "sku": "string",
      "variantId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `latestNegativeStockDate` | string |  |
| `locationId` | number |  |
| `name` | string |  |
| `sku` | string |  |
| `variantId` | number |  |

## Native endpoint

Through the native Katana API, this operation is `GET /negative_stock` (base URL `https://api.katanamrp.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-variants-with-negative-stock.md) for the provider-specific parameters and requirements.

