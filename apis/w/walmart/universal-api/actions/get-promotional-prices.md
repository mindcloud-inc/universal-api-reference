# Walmart: Get Promotional Prices

Retrieves a list of promotional prices for a single SKU.

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-promotional-prices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-promotional-prices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sku": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-promotional-prices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sku": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sku` | string | yes | An arbitrary alphanumeric unique ID, specified by the seller, which identifies each item. This will be used by the seller in the XSD file to refer to each item. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pricingList": {
        "pricing": [
          {
            "comparisonPriceType": "string",
            "currentPrice": {
              "perUnitValue": {
                "amount": 1,
                "currency": "string"
              },
              "uomType": "string",
              "value": {
                "amount": 1,
                "currency": "string"
              }
            },
            "currentPriceType": "string",
            "effectiveDate": "2026-05-07T12:00:00.000Z",
            "expirationDate": "2026-05-07T12:00:00.000Z",
            "priceDisplayCodes": {
              "isClearance": true,
              "isReducedPrice": true,
              "isRollback": true,
              "isStrikethrough": true,
              "submapType": "string"
            },
            "promoId": "string"
          }
        ],
        "replaceAll": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pricingList.pricing[].comparisonPriceType` | string |  |
| `pricingList.pricing[].currentPrice.perUnitValue.amount` | number |  |
| `pricingList.pricing[].currentPrice.perUnitValue.currency` | string |  |
| `pricingList.pricing[].currentPrice.uomType` | string |  |
| `pricingList.pricing[].currentPrice.value.amount` | number |  |
| `pricingList.pricing[].currentPrice.value.currency` | string |  |
| `pricingList.pricing[].currentPriceType` | string |  |
| `pricingList.pricing[].effectiveDate` | date |  |
| `pricingList.pricing[].expirationDate` | date |  |
| `pricingList.pricing[].priceDisplayCodes.isClearance` | boolean |  |
| `pricingList.pricing[].priceDisplayCodes.isReducedPrice` | boolean |  |
| `pricingList.pricing[].priceDisplayCodes.isRollback` | boolean |  |
| `pricingList.pricing[].priceDisplayCodes.isStrikethrough` | boolean |  |
| `pricingList.pricing[].priceDisplayCodes.submapType` | string |  |
| `pricingList.pricing[].promoId` | string |  |
| `pricingList.replaceAll` | boolean |  |

## Native endpoint

Through the native Walmart API, this operation is `GET v3/promo/sku/:sku` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-promotional-prices.md) for the provider-specific parameters and requirements.

