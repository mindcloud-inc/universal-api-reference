# Paddle: Get Price

Retrieves a price from Paddle.

```
POST https://connect.mindcloud.co/v2/universal/apps/paddle/actions/get-price/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paddle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paddle/actions/get-price/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paddle/actions/get-price/run', {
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
| `priceId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billing_cycle": {
        "frequency": 1,
        "interval": "string"
      },
      "created_at": "2026-05-07T12:00:00.000Z",
      "custom_data": {
        "features": {
          "aircraft_performance": true,
          "compliance_monitoring": true,
          "flight_log_management": true,
          "payment_by_invoice": true,
          "route_planning": true,
          "sso": true
        },
        "suggested_addons": [
          [
            "string"
          ]
        ],
        "upgrade_description": "string"
      },
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "product_id": "string",
      "quantity": {
        "maximum": 1,
        "minimum": 1
      },
      "status": "string",
      "tax_mode": "string",
      "type": "string",
      "unit_price": {
        "amount": "string",
        "currency_code": "string"
      },
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billing_cycle.frequency` | number |  |
| `billing_cycle.interval` | string |  |
| `created_at` | date |  |
| `custom_data.features.aircraft_performance` | boolean |  |
| `custom_data.features.compliance_monitoring` | boolean |  |
| `custom_data.features.flight_log_management` | boolean |  |
| `custom_data.features.payment_by_invoice` | boolean |  |
| `custom_data.features.route_planning` | boolean |  |
| `custom_data.features.sso` | boolean |  |
| `custom_data.suggested_addons[]` | array<string> |  |
| `custom_data.upgrade_description` | string |  |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `product_id` | string |  |
| `quantity.maximum` | number |  |
| `quantity.minimum` | number |  |
| `status` | string |  |
| `tax_mode` | string |  |
| `type` | string |  |
| `unit_price.amount` | string |  |
| `unit_price.currency_code` | string |  |
| `updated_at` | date |  |

## Native endpoint

Through the native Paddle API, this operation is `GET prices/{price_id}` (base URL `https://api.paddle.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-price.md) for the provider-specific parameters and requirements.

