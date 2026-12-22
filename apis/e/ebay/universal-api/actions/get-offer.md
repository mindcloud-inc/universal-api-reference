# eBay: Get Offer

Retrieve an Offer by it's unique offer ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/ebay/actions/get-offer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eBay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ebay/actions/get-offer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "offerID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ebay/actions/get-offer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "offerID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `offerID` | string | yes | The unique ID of an offer to retrieve. Use the "List Offers by SKU" action to retrieve offer IDs. |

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

Through the native eBay API, this operation is `GET sell/inventory/v1/offer/:offerID` (base URL `https://api.ebay.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-offer.md) for the provider-specific parameters and requirements.

