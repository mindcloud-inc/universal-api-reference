# Kiwify: Get Sale

Retrieves a sale from Kiwify.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiwify/actions/get-sale/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kiwify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwify/actions/get-sale/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiwify/actions/get-sale/run', {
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
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "affiliate_commission": {},
      "approved_date": "string",
      "boleto_url": "https://example.com",
      "card_last_digits": "string",
      "card_rejection_reason": "string",
      "card_type": "string",
      "created_at": "string",
      "customer": {},
      "id": "string",
      "installments": 1,
      "is_one_click": true,
      "net_amount": 1,
      "parent_order_id": "string",
      "payment": {},
      "payment_method": "string",
      "product": {},
      "reference": "string",
      "refunded_at": "string",
      "revenue_partners": [
        "string"
      ],
      "sale_type": "string",
      "status": "string",
      "tracking": {},
      "two_cards": true,
      "type": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliate_commission` | object |  |
| `approved_date` | string |  |
| `boleto_url` | string |  |
| `card_last_digits` | string |  |
| `card_rejection_reason` | string |  |
| `card_type` | string |  |
| `created_at` | string |  |
| `customer` | object |  |
| `id` | string |  |
| `installments` | number |  |
| `is_one_click` | boolean |  |
| `net_amount` | number |  |
| `parent_order_id` | string |  |
| `payment` | object |  |
| `payment_method` | string |  |
| `product` | object |  |
| `reference` | string |  |
| `refunded_at` | string |  |
| `revenue_partners` | array<string> |  |
| `sale_type` | string |  |
| `status` | string |  |
| `tracking` | object |  |
| `two_cards` | boolean |  |
| `type` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Kiwify API, this operation is `GET /v1/sales/:id` (base URL `https://public-api.kiwify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sale.md) for the provider-specific parameters and requirements.

