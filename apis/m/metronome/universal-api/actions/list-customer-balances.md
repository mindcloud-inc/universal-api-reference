# Metronome: List Customer Balances

Retrieves balances for a customer from Metronome.

```
POST https://connect.mindcloud.co/v2/universal/apps/metronome/actions/list-customer-balances/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metronome `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metronome/actions/list-customer-balances/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metronome/actions/list-customer-balances/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string"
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
| `customerId` | string | yes | The customer ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "access_schedule": {
        "credit_type": {
          "id": "string",
          "name": "Ava Chen"
        },
        "schedule_items": [
          {
            "amount": 1,
            "ending_before": "2026-05-07T12:00:00.000Z",
            "id": "string",
            "starting_at": "2026-05-07T12:00:00.000Z"
          }
        ]
      },
      "amount": 1,
      "balance": 1,
      "contract": {
        "id": "string"
      },
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "priority": 1,
      "product": {
        "id": "string",
        "name": "Ava Chen"
      },
      "rate_type": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `access_schedule.credit_type.id` | string |  |
| `access_schedule.credit_type.name` | string |  |
| `access_schedule.schedule_items[].amount` | number |  |
| `access_schedule.schedule_items[].ending_before` | date |  |
| `access_schedule.schedule_items[].id` | string |  |
| `access_schedule.schedule_items[].starting_at` | date |  |
| `amount` | number |  |
| `balance` | number |  |
| `contract.id` | string |  |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `priority` | number |  |
| `product.id` | string |  |
| `product.name` | string |  |
| `rate_type` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Metronome API, this operation is `POST /v1/contracts/customerBalances/list` (base URL `https://api.metronome.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-customer-balances.md) for the provider-specific parameters and requirements.

