# Payhip: List Coupons

Retrieves a paginated list of coupons from Payhip.

```
POST https://connect.mindcloud.co/v2/universal/apps/payhip/actions/list-coupons/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Payhip `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payhip/actions/list-coupons/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/payhip/actions/list-coupons/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "amountOff": 1,
      "code": "string",
      "collectionId": "string",
      "couponType": "string",
      "endDate": "string",
      "id": "string",
      "minimumPurchaseAmount": 1,
      "notes": "string",
      "percentOff": 1,
      "productKey": "string",
      "startDate": "string",
      "usageLimit": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountOff` | number | Fixed discount amount when present. |
| `code` | string | Coupon code. |
| `collectionId` | string | Target collection identifier when scoped to a collection. |
| `couponType` | string | The coupon scope type. |
| `endDate` | string | Coupon end date when configured. |
| `id` | string | Payhip coupon identifier. |
| `minimumPurchaseAmount` | number | Minimum purchase threshold when configured. |
| `notes` | string | Internal coupon notes. |
| `percentOff` | number | Percentage discount amount when present. |
| `productKey` | string | Target product key when scoped to a product. |
| `startDate` | string | Coupon start date when configured. |
| `usageLimit` | number | Maximum redemptions when configured. |

## Native endpoint

Through the native Payhip API, this operation is `GET /coupons` (base URL `https://payhip.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-coupons.md) for the provider-specific parameters and requirements.

