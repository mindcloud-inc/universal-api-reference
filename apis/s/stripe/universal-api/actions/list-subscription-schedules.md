# Stripe: List Subscription Schedules



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-subscription-schedules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-subscription-schedules/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-subscription-schedules/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customer` | string | no | Example: `cus_...`. |
| `scheduled` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canceledAt": 1,
      "completedAt": 1,
      "created": 1,
      "currentPhase": {},
      "customer": "string",
      "endBehavior": "string",
      "id": "string",
      "phases": [
        {}
      ],
      "releasedAt": 1,
      "status": "string",
      "subscription": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canceledAt` | number |  |
| `completedAt` | number |  |
| `created` | number |  |
| `currentPhase` | object |  |
| `customer` | string |  |
| `endBehavior` | string |  |
| `id` | string |  |
| `phases` | array<object> |  |
| `releasedAt` | number |  |
| `status` | string |  |
| `subscription` | string |  |

## Native endpoint

Through the native Stripe API, this operation is `GET subscription_schedules` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-subscription-schedules.md) for the provider-specific parameters and requirements.

