# Walmart: List Price Incentive Items



```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-price-incentive-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-price-incentive-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "incentiveStatus": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-price-incentive-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "incentiveStatus": "string"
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
| `incentiveStatus` | list<string> | yes |  |
| `incentiveType` | list<string> | no |  |
| `sortBy` | string | no |  |
| `sortOrder` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseReferralFee": 1,
      "currentPrice": 1,
      "enrollmentDate": "string",
      "enrollmentType": "string",
      "expirationDate": "string",
      "incentiveId": "string",
      "incentiveStatus": "string",
      "incentiveType": "string",
      "inventoryCount": "string",
      "itemId": "string",
      "productImageUrl": "https://example.com",
      "productName": "Ava Chen",
      "productUrl": "https://example.com",
      "reducedReferralFee": 1,
      "shippingPrice": 1,
      "skuId": "string",
      "startDate": "string",
      "targetPrice": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseReferralFee` | number |  |
| `currentPrice` | number |  |
| `enrollmentDate` | string |  |
| `enrollmentType` | string |  |
| `expirationDate` | string |  |
| `incentiveId` | string |  |
| `incentiveStatus` | string |  |
| `incentiveType` | string |  |
| `inventoryCount` | string |  |
| `itemId` | string |  |
| `productImageUrl` | string |  |
| `productName` | string |  |
| `productUrl` | string |  |
| `reducedReferralFee` | number |  |
| `shippingPrice` | number |  |
| `skuId` | string |  |
| `startDate` | string |  |
| `targetPrice` | number |  |

## Native endpoint

Through the native Walmart API, this operation is `GET /v3/price/incentives` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-price-incentive-items.md) for the provider-specific parameters and requirements.

