# Reepay: Create Subscription

Creates a new subscription in Reepay.

```
POST https://connect.mindcloud.co/v2/universal/apps/reepay/actions/create-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reepay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reepay/actions/create-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "plan": "string",
    "signup_method": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reepay/actions/create-subscription/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "plan": "string",
      "signup_method": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `amount` | number | no |  |
| `amount_incl_vat` | boolean | no |  |
| `cost_center` | string | no |  |
| `create_customer` | object | no |  |
| `customer` | string | no |  |
| `end_date` | string | no |  |
| `generate_handle` | boolean | no |  |
| `grace_duration` | number | no |  |
| `handle` | string | no |  |
| `metadata` | object | no |  |
| `no_setup_fee` | boolean | no |  |
| `no_trial` | boolean | no |  |
| `notice_period_unit_type` | string | no |  |
| `notice_periods` | number | no |  |
| `plan` | string | yes |  |
| `plan_version` | number | no |  |
| `po_number` | string | no |  |
| `quantity` | number | no |  |
| `show_terms` | boolean | no |  |
| `signup_method` | string | yes |  |
| `source` | string | no |  |
| `start_date` | string | no |  |
| `test` | boolean | no |  |
| `trial_period` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activated": "2026-05-07T12:00:00.000Z",
      "cancelled_amount": 1,
      "cancelled_date": "2026-05-07T12:00:00.000Z",
      "cancelled_invoices": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "current_period_start": "2026-05-07T12:00:00.000Z",
      "customer": "string",
      "expires": "2026-05-07T12:00:00.000Z",
      "failed_amount": 1,
      "failed_invoices": 1,
      "first_period_start": "2026-05-07T12:00:00.000Z",
      "grace_duration": 1,
      "handle": "string",
      "has_started": true,
      "hosted_page_links": {
        "payment_info": "https://example.com"
      },
      "in_trial": true,
      "is_cancelled": true,
      "next_period_start": "2026-05-07T12:00:00.000Z",
      "payment_method_added": true,
      "pending_amount": 1,
      "pending_change": {
        "created": "2026-05-07T12:00:00.000Z",
        "pending": true,
        "quantity": 1
      },
      "pending_invoices": 1,
      "plan": "string",
      "plan_version": 1,
      "quantity": 1,
      "refunded_amount": 1,
      "renewal_count": 1,
      "renewing": true,
      "settled_amount": 1,
      "settled_invoices": 1,
      "start_date": "2026-05-07T12:00:00.000Z",
      "state": "string",
      "test": true,
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activated` | date |  |
| `cancelled_amount` | number |  |
| `cancelled_date` | date |  |
| `cancelled_invoices` | number |  |
| `created` | date |  |
| `currency` | string |  |
| `current_period_start` | date |  |
| `customer` | string |  |
| `expires` | date |  |
| `failed_amount` | number |  |
| `failed_invoices` | number |  |
| `first_period_start` | date |  |
| `grace_duration` | number |  |
| `handle` | string |  |
| `has_started` | boolean |  |
| `hosted_page_links.payment_info` | string |  |
| `in_trial` | boolean |  |
| `is_cancelled` | boolean |  |
| `next_period_start` | date |  |
| `payment_method_added` | boolean |  |
| `pending_amount` | number |  |
| `pending_change.created` | date |  |
| `pending_change.pending` | boolean |  |
| `pending_change.quantity` | number |  |
| `pending_invoices` | number |  |
| `plan` | string |  |
| `plan_version` | number |  |
| `quantity` | number |  |
| `refunded_amount` | number |  |
| `renewal_count` | number |  |
| `renewing` | boolean |  |
| `settled_amount` | number |  |
| `settled_invoices` | number |  |
| `start_date` | date |  |
| `state` | string |  |
| `test` | boolean |  |
| `timezone` | string |  |

## Native endpoint

Through the native Reepay API, this operation is `POST /v1/subscription` (base URL `https://api.frisbii.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-subscription.md) for the provider-specific parameters and requirements.

