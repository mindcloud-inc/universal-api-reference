# Starshipit: Search Products



```
POST https://connect.mindcloud.co/v2/universal/apps/starshipit/actions/search-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Starshipit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starshipit/actions/search-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchTerm": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/starshipit/actions/search-products/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searchTerm": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `searchTerm` | string | yes | "" or "shoe" (Mandatory) |
| `pageNumber` | string | no |  |
| `pageSize` | string | no | Min: 10 Max: 2000 |
| `skipRecords` | string | no |  |
| `sortColumn` | string | no | Barcode \| BinLocation \| Brand \| Colour \| Country \| CustomsDescription \| DangerousGoodsType \| Height \| HSCode \| Length \| Manufacturer \| Materials \| Model \| Price \| Purpose \| Size \| Sku \| Title \| Weight \| Width |
| `sortDirection` | string | no | Ascending \| Descending |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "products": [
          {
            "binLocation": "string",
            "color": "string",
            "country": "string",
            "height": 1,
            "hsCode": "string",
            "id": 1,
            "length": 1,
            "price": 1,
            "size": "string",
            "sku": "string",
            "title": "string",
            "weight": 1,
            "width": 1
          }
        ],
        "success": true
      },
      "pageNumber": 1,
      "pageSize": 1,
      "succeeded": true,
      "totalPages": 1,
      "totalRecords": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.products` | array<object> |  |
| `data.products[].binLocation` | string |  |
| `data.products[].color` | string |  |
| `data.products[].country` | string |  |
| `data.products[].height` | number |  |
| `data.products[].hsCode` | string |  |
| `data.products[].id` | number |  |
| `data.products[].length` | number |  |
| `data.products[].price` | number |  |
| `data.products[].size` | string |  |
| `data.products[].sku` | string |  |
| `data.products[].title` | string |  |
| `data.products[].weight` | number |  |
| `data.products[].width` | number |  |
| `data.success` | boolean |  |
| `pageNumber` | number |  |
| `pageSize` | number |  |
| `succeeded` | boolean |  |
| `totalPages` | number |  |
| `totalRecords` | number |  |

## Native endpoint

Through the native Starshipit API, this operation is `GET /products` (base URL `https://api.starshipit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-products.md) for the provider-specific parameters and requirements.

