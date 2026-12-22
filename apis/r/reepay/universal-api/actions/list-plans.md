# Reepay: List Plans

Retrieves plans from Reepay.

```
POST https://connect.mindcloud.co/v2/universal/apps/reepay/actions/list-plans/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reepay `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reepay/actions/list-plans/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reepay/actions/list-plans/run', {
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
      "amount": 1,
      "amount_incl_vat": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "dunning_plan": "string",
      "effective_setup_fee_amount_incl_vat": 1,
      "effective_setup_fee_vat": 1,
      "fixed_trial_days": 1,
      "handle": "string",
      "include_zero_amount": true,
      "interval_length": 1,
      "name": "Ava Chen",
      "partial_period_handling": "string",
      "partial_proration_days": 1,
      "prepaid": true,
      "quantity": 1,
      "schedule_type": "string",
      "state": "string",
      "vat": 1,
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `amount_incl_vat` | number |  |
| `created` | date |  |
| `currency` | string |  |
| `dunning_plan` | string |  |
| `effective_setup_fee_amount_incl_vat` | number |  |
| `effective_setup_fee_vat` | number |  |
| `fixed_trial_days` | number |  |
| `handle` | string |  |
| `include_zero_amount` | boolean |  |
| `interval_length` | number |  |
| `name` | string |  |
| `partial_period_handling` | string |  |
| `partial_proration_days` | number |  |
| `prepaid` | boolean |  |
| `quantity` | number |  |
| `schedule_type` | string |  |
| `state` | string |  |
| `vat` | number |  |
| `version` | number |  |

## Native endpoint

Through the native Reepay API, this operation is `GET /v1/list/plan` (base URL `https://api.frisbii.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-plans.md) for the provider-specific parameters and requirements.

