# Checkout Page: Update Product

Updates a product in Checkout Page.

```
POST https://connect.mindcloud.co/v2/universal/apps/checkoutPage/actions/update-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Checkout Page `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/checkoutPage/actions/update-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/checkoutPage/actions/update-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | string | yes | Unique identifier. Must be in BSON ObjectId format. |
| `title` | string | no |  |
| `description` | string | no |  |
| `price` | object | no |  |
| `sku` | string | no |  |
| `hasUnlimitedStock` | boolean | no |  |
| `stock` | number | no |  |
| `taxBehavior` | string | no | If Stripe Tax is enabled, determines the behaviour of Stripe Tax. Defaults to your Stripe Tax settings. |
| `taxCode` | string | no |  |
| `imageIds[]` | array<string> | no | Images for the product. Provide a list of image file IDs. Use the `/files/upload` API to add images. |
| `fileIds[]` | array<string> | no | Files for the product. Available to the customer after purchase. |
| `variantsRequired` | boolean | no |  |
| `variants[]` | array<object> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "description": "string",
      "discounts": [
        {}
      ],
      "fileIds": [
        "string"
      ],
      "generateLicenseKeys": true,
      "hasUnlimitedStock": true,
      "id": "string",
      "media": [
        {}
      ],
      "price": {},
      "sku": "string",
      "stock": 1,
      "taxBehavior": "string",
      "taxCode": "string",
      "title": "string",
      "type": "string",
      "updatedAt": "string",
      "variants": [
        {}
      ],
      "variantsRequired": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | When the product was created. |
| `description` | string | Product description as rendered HTML. |
| `discounts` | array<object> | Bulk discounts configured for the product. |
| `fileIds` | array<string> | List of file ids attached to this product. |
| `generateLicenseKeys` | boolean | Whether license keys are generated for purchases of this product. |
| `hasUnlimitedStock` | boolean | Whether stock is unlimited. |
| `id` | string | Unique identifier for the product. |
| `media` | array<object> | Product main image and gallery. |
| `price` | object | Pricing configuration for this product. |
| `sku` | string | Stock keeping unit. |
| `stock` | number | Available stock quantity. |
| `taxBehavior` | string | Tax calculation behavior. |
| `taxCode` | string | Stripe tax code. |
| `title` | string | Product title. |
| `type` | string | Type of product (one-time charge or subscription). |
| `updatedAt` | string | When the product was last updated. |
| `variants` | array<object> | Product variants and options. |
| `variantsRequired` | boolean | Whether variant selection is required. |

## Native endpoint

Through the native Checkout Page API, this operation is `PATCH /v1/products/:productId` (base URL `https://api.checkoutpage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-product.md) for the provider-specific parameters and requirements.

