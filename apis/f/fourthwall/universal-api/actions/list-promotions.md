# Fourthwall: List Promotions

Retrieves a list of promotions from Fourthwall.

```
POST https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/list-promotions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fourthwall `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/list-promotions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/list-promotions/run', {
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
      "appliesTo": {
        "type": "string"
      },
      "code": "string",
      "discount": {
        "percentage": 1,
        "shippingOption": "string",
        "type": "string"
      },
      "id": "string",
      "limits": {
        "maximumUsesNumber": 1,
        "oneUsePerCustomer": true
      },
      "requirements": {
        "minimumOrderValue": 1
      },
      "status": "string",
      "type": "string",
      "usageCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appliesTo.type` | string | Which items or order scope the promotion applies to. |
| `code` | string | Promotion code shown to customers. |
| `discount.percentage` | number | Percentage discount amount when applicable. |
| `discount.shippingOption` | string | Shipping discount behavior. |
| `discount.type` | string | Discount type. |
| `id` | string | Fourthwall promotion ID. |
| `limits.maximumUsesNumber` | number | Maximum allowed uses when configured. |
| `limits.oneUsePerCustomer` | boolean | Whether each customer can use the promotion only once. |
| `requirements.minimumOrderValue` | number | Minimum order value required to apply the promotion. |
| `status` | string | Current promotion status. |
| `type` | string | Promotion type. |
| `usageCount` | number | How many times the promotion has been used. |

## Native endpoint

Through the native Fourthwall API, this operation is `GET /open-api/v1.0/promotions` (base URL `https://api.fourthwall.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-promotions.md) for the provider-specific parameters and requirements.

