# Open Letter Connect: Get Product Details

Retrieves product details from Open Letter Connect.

```
POST https://connect.mindcloud.co/v2/universal/apps/openLetterConnect/actions/get-product-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open Letter Connect `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openLetterConnect/actions/get-product-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openLetterConnect/actions/get-product-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productType` | string | yes | The product type to inspect, for example Personal Letters. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deliveryDuration": {
        "First Class": "string",
        "First Class Forever": "string",
        "Standard Class": "string"
      },
      "deliveryType": [
        [
          "string"
        ]
      ],
      "envelopeType": [
        [
          "string"
        ]
      ],
      "paperSize": [
        [
          "string"
        ]
      ],
      "paperType": [
        [
          "string"
        ]
      ],
      "postageType": [
        [
          "string"
        ]
      ],
      "productType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deliveryDuration.First Class` | string | Quoted delivery window for First Class delivery. |
| `deliveryDuration.First Class Forever` | string | Quoted delivery window for First Class Forever delivery. |
| `deliveryDuration.Standard Class` | string | Quoted delivery window for Standard Class delivery. |
| `deliveryType[]` | array<string> | Available delivery types for the selected product type. |
| `envelopeType[]` | array<string> | Available envelope types for the selected product type. |
| `paperSize[]` | array<string> | Available paper sizes for the selected product type. |
| `paperType[]` | array<string> | Available paper types for the selected product type. |
| `postageType[]` | array<string> | Available postage types for the selected product type. |
| `productType` | string | Product type that was queried. |

## Native endpoint

Through the native Open Letter Connect API, this operation is `POST /products/details` (base URL `https://api.openletterconnect.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product-details.md) for the provider-specific parameters and requirements.

