# Metronome: Get Contract

Retrieves a contract from Metronome.

```
POST https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-contract/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metronome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-contract/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string",
    "contractId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-contract/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string",
      "contractId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | yes | The customer ID. |
| `contractId` | string | yes | The contract ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "created_by": "string",
      "customer_id": "string",
      "id": "string",
      "multiplier_override_prioritization": "string",
      "name": "Ava Chen",
      "rate_card_id": "string",
      "starting_at": "2026-05-07T12:00:00.000Z",
      "subscriptions": [
        {
          "collection_schedule": "string",
          "fiat_credit_type_id": "string",
          "id": "string",
          "proration": {
            "invoice_behavior": "string",
            "is_prorated": true
          },
          "quantity_management_mode": "string",
          "quantity_schedule": [
            {
              "quantity": 1,
              "starting_at": "2026-05-07T12:00:00.000Z"
            }
          ],
          "starting_at": "2026-05-07T12:00:00.000Z",
          "subscription_rate": {
            "billing_frequency": "string",
            "product": {
              "id": "string",
              "name": "Ava Chen"
            }
          }
        }
      ],
      "usage_statement_schedule": {
        "billing_anchor_date": "2026-05-07T12:00:00.000Z",
        "frequency": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `created_by` | string |  |
| `customer_id` | string |  |
| `id` | string |  |
| `multiplier_override_prioritization` | string |  |
| `name` | string |  |
| `rate_card_id` | string |  |
| `starting_at` | date |  |
| `subscriptions[].collection_schedule` | string |  |
| `subscriptions[].fiat_credit_type_id` | string |  |
| `subscriptions[].id` | string |  |
| `subscriptions[].proration.invoice_behavior` | string |  |
| `subscriptions[].proration.is_prorated` | boolean |  |
| `subscriptions[].quantity_management_mode` | string |  |
| `subscriptions[].quantity_schedule[].quantity` | number |  |
| `subscriptions[].quantity_schedule[].starting_at` | date |  |
| `subscriptions[].starting_at` | date |  |
| `subscriptions[].subscription_rate.billing_frequency` | string |  |
| `subscriptions[].subscription_rate.product.id` | string |  |
| `subscriptions[].subscription_rate.product.name` | string |  |
| `usage_statement_schedule.billing_anchor_date` | date |  |
| `usage_statement_schedule.frequency` | string |  |

## Native endpoint

Through the native Metronome API, this operation is `POST /v2/contracts/get` (base URL `https://api.metronome.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contract.md) for the provider-specific parameters and requirements.

