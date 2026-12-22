# Reepay: Create Customer

Creates a new customer in Reepay.

```
POST https://connect.mindcloud.co/v2/universal/apps/reepay/actions/create-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reepay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reepay/actions/create-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reepay/actions/create-customer/run', {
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
| `address` | string | no |  |
| `address2` | string | no |  |
| `city` | string | no |  |
| `company` | string | no |  |
| `country` | string | no |  |
| `debtor_id` | number | no |  |
| `dunning_email` | string | no |  |
| `email` | string | no |  |
| `first_name` | string | no |  |
| `generate_handle` | boolean | no |  |
| `handle` | string | no |  |
| `invoice_email` | string | no |  |
| `language` | string | no |  |
| `last_name` | string | no |  |
| `metadata` | object | no |  |
| `phone` | string | no |  |
| `postal_code` | string | no |  |
| `test` | boolean | no |  |
| `vat` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active_subscriptions": 1,
      "cancelled_amount": 1,
      "cancelled_invoices": 1,
      "cancelled_subscriptions": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "failed_amount": 1,
      "failed_invoices": 1,
      "first_name": "Ava",
      "handle": "string",
      "last_name": "Chen",
      "pending_amount": 1,
      "pending_invoices": 1,
      "refunded_amount": 1,
      "settled_amount": 1,
      "settled_invoices": 1,
      "subscriptions": 1,
      "test": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active_subscriptions` | number |  |
| `cancelled_amount` | number |  |
| `cancelled_invoices` | number |  |
| `cancelled_subscriptions` | number |  |
| `created` | date |  |
| `email` | string |  |
| `failed_amount` | number |  |
| `failed_invoices` | number |  |
| `first_name` | string |  |
| `handle` | string |  |
| `last_name` | string |  |
| `pending_amount` | number |  |
| `pending_invoices` | number |  |
| `refunded_amount` | number |  |
| `settled_amount` | number |  |
| `settled_invoices` | number |  |
| `subscriptions` | number |  |
| `test` | boolean |  |

## Native endpoint

Through the native Reepay API, this operation is `POST /v1/customer` (base URL `https://api.frisbii.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-customer.md) for the provider-specific parameters and requirements.

