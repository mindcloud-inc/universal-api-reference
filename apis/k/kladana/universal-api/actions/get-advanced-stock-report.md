# Kladana: Get Advanced Stock Report

Retrieves the advanced stock report from Kladana.

```
POST https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-advanced-stock-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kladana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-advanced-stock-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-advanced-stock-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "article": "string",
      "assortment": {},
      "available": 1,
      "awaiting": 1,
      "code": "string",
      "inTransit": 1,
      "minPrice": 1,
      "name": "Ava Chen",
      "price": 1,
      "quantity": 1,
      "reserve": 1,
      "salePrice": 1,
      "stock": 1,
      "uom": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `article` | string | Article or SKU. |
| `assortment` | object | Assortment item reference. |
| `available` | number | Available quantity. |
| `awaiting` | number | Awaiting quantity. |
| `code` | string | Internal code. |
| `inTransit` | number | Quantity in transit. |
| `minPrice` | number | Minimum price value. |
| `name` | string | Assortment item name. |
| `price` | number | Price value. |
| `quantity` | number | Total quantity. |
| `reserve` | number | Reserved quantity. |
| `salePrice` | number | Sale price value. |
| `stock` | number | Current stock balance. |
| `uom` | object | Unit of measure. |

## Native endpoint

Through the native Kladana API, this operation is `GET /report/stock/all` (base URL `https://api.kladana.com/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-advanced-stock-report.md) for the provider-specific parameters and requirements.

