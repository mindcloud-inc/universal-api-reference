# Megaventory: Get Product Pricing

Retrieves pricing for a product from Megaventory.

```
POST https://connect.mindcloud.co/v2/universal/apps/megaventory/actions/get-product-pricing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Megaventory `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/megaventory/actions/get-product-pricing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/megaventory/actions/get-product-pricing/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ProductId` | number | no | Megaventory product ID to price. |
| `DocumentTypeId` | number | no | Document type that affects the calculated price. |
| `Quantity` | number | no | Quantity used for the price lookup. |
| `SupplierClientId` | number | no | Supplier or client context for the price lookup. |
| `Currency` | string | no | Currency code for the requested price. |
| `IssueDate` | date | no | Date Megaventory should use when resolving the price. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "PricingDetails": [
        {}
      ],
      "ResponseStatus": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `PricingDetails` | array<object> |  |
| `ResponseStatus` | object |  |

## Native endpoint

Through the native Megaventory API, this operation is `POST /json/reply/ProductPriceGet` (base URL `https://api.megaventory.com/v2017a`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product-pricing.md) for the provider-specific parameters and requirements.

