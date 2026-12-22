# Xola: Retrieve Coupon

Retrieves a coupon from Xola by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/xola/actions/retrieve-coupon/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xola `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xola/actions/retrieve-coupon/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xola/actions/retrieve-coupon/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Coupon identifier from Xola. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "discount": {
        "amount": 1,
        "amountType": "string"
      },
      "id": "string",
      "object": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Coupon code. |
| `discount.amount` | number | Discount amount. |
| `discount.amountType` | string | Discount amount type. |
| `id` | string | Coupon identifier. |
| `object` | string | Xola object type. |

## Native endpoint

Through the native Xola API, this operation is `GET /coupons/{id}` (base URL `https://sandbox.xola.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-coupon.md) for the provider-specific parameters and requirements.

