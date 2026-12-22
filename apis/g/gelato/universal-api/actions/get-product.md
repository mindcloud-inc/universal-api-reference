# Gelato: Get Product

Retrieves a product from Gelato by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/gelato/actions/get-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gelato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gelato/actions/get-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productUid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gelato/actions/get-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productUid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productUid` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {},
      "dimensions": {},
      "isPrintable": true,
      "isStockable": true,
      "productUid": "string",
      "supportedCountries": [
        "string"
      ],
      "weight": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | object | Product attributes returned by Gelato. |
| `dimensions` | object | Product dimensions. |
| `isPrintable` | boolean | Whether the product can be printed. |
| `isStockable` | boolean | Whether the product is stockable. |
| `productUid` | string | Gelato product identifier. |
| `supportedCountries` | array<string> | Countries where the product is supported. |
| `weight` | object | Product weight details. |

## Native endpoint

Through the native Gelato API, this operation is `GET https://product.gelatoapis.com/v3/products/{{productUid}}` (base URL `https://order.gelatoapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product.md) for the provider-specific parameters and requirements.

