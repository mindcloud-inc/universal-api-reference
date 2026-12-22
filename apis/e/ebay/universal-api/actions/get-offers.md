# eBay: List Offers by SKU

Retrieves all existing offers for the specified SKU value. With options to limit the retrieved offers to a specific eBay marketplace, or a listing format.

```
POST https://connect.mindcloud.co/v2/universal/apps/ebay/actions/get-offers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eBay `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ebay/actions/get-offers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sku": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ebay/actions/get-offers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sku": "string"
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
| `sku` | string | yes | The seller-defined SKU value. All offers associated with this product are returned in the response. |
| `format` | string | no | This value sets the listing format for the offers being retrieved. Pass this parameter when you only want to see offers in a specified listing format, such as FIXED_PRICE or AUCTION. |
| `marketplace_id` | list<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availableQuantity": 1,
      "categoryId": "string",
      "format": "string",
      "hideBuyerDetails": true,
      "includeCatalogProductDetails": true,
      "listingDuration": "string",
      "listingPolicies": {
        "eBayPlusIfEligible": true
      },
      "marketplaceId": "string",
      "merchantLocationKey": "string",
      "offerId": "string",
      "pricingSummary": {
        "price": {
          "currency": "string",
          "value": "string"
        }
      },
      "sku": "string",
      "status": "string",
      "tax": {
        "applyTax": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableQuantity` | number |  |
| `categoryId` | string |  |
| `format` | string |  |
| `hideBuyerDetails` | boolean |  |
| `includeCatalogProductDetails` | boolean |  |
| `listingDuration` | string |  |
| `listingPolicies.eBayPlusIfEligible` | boolean |  |
| `marketplaceId` | string |  |
| `merchantLocationKey` | string |  |
| `offerId` | string |  |
| `pricingSummary.price.currency` | string |  |
| `pricingSummary.price.value` | string |  |
| `sku` | string |  |
| `status` | string |  |
| `tax.applyTax` | boolean |  |

## Native endpoint

Through the native eBay API, this operation is `GET sell/inventory/v1/offer` (base URL `https://api.ebay.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-offers.md) for the provider-specific parameters and requirements.

