# Reepay: List Subscriptions

Retrieves subscriptions from Reepay.

```
POST https://connect.mindcloud.co/v2/universal/apps/reepay/actions/list-subscriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reepay `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reepay/actions/list-subscriptions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reepay/actions/list-subscriptions/run', {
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
      "activated": "2026-05-07T12:00:00.000Z",
      "created": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "current_period_start": "2026-05-07T12:00:00.000Z",
      "customer": "string",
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
      "renewal_count": 1,
      "renewing": true,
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
| `created` | date |  |
| `currency` | string |  |
| `current_period_start` | date |  |
| `customer` | string |  |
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
| `renewal_count` | number |  |
| `renewing` | boolean |  |
| `start_date` | date |  |
| `state` | string |  |
| `test` | boolean |  |
| `timezone` | string |  |

## Native endpoint

Through the native Reepay API, this operation is `GET /v1/list/subscription` (base URL `https://api.frisbii.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-subscriptions.md) for the provider-specific parameters and requirements.

