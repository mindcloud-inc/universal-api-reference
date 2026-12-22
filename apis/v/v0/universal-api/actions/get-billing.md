# v0: Get Billing

Retrieves billing details for the current user in v0.

```
POST https://connect.mindcloud.co/v2/universal/apps/v0/actions/get-billing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a v0 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/v0/actions/get-billing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/v0/actions/get-billing/run', {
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
| `scope` | string | no | Optionally scope billing data to a project ID or slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingType": "string",
      "data": {
        "balance": {
          "remaining": 1,
          "total": 1
        },
        "billingCycle": {
          "end": 1,
          "start": 1
        },
        "onDemand": {
          "balance": 1
        },
        "plan": "string",
        "role": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingType` | string |  |
| `data.balance.remaining` | number |  |
| `data.balance.total` | number |  |
| `data.billingCycle.end` | number |  |
| `data.billingCycle.start` | number |  |
| `data.onDemand.balance` | number |  |
| `data.plan` | string |  |
| `data.role` | string |  |

## Native endpoint

Through the native v0 API, this operation is `GET /v1/user/billing` (base URL `https://api.v0.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-billing.md) for the provider-specific parameters and requirements.

