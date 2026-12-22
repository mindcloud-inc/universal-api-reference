# Fourthwall: Get Promotion

Retrieves a promotion from Fourthwall by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/get-promotion/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fourthwall `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/get-promotion/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "promotionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/get-promotion/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "promotionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `promotionId` | string | yes | The promotion ID. |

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

Through the native Fourthwall API, this operation is `GET /open-api/v1.0/promotions/:promotionId` (base URL `https://api.fourthwall.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-promotion.md) for the provider-specific parameters and requirements.

