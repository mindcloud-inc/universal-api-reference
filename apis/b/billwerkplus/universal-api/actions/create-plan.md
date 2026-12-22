# Billwerkplus: Create Plan

Creates a plan in Billwerkplus.

```
POST https://connect.mindcloud.co/v2/universal/apps/billwerkplus/actions/create-plan/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billwerkplus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billwerkplus/actions/create-plan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "handle": "string",
    "amount": 1,
    "scheduleType": "string",
    "intervalLength": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billwerkplus/actions/create-plan/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "handle": "string",
      "amount": 1,
      "scheduleType": "string",
      "intervalLength": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Plan name. |
| `handle` | string | yes | Unique plan handle. |
| `amount` | number | yes | Plan amount in the smallest account currency unit. |
| `scheduleType` | string | yes | Plan scheduling type. |
| `intervalLength` | number | yes | Number of schedule units between renewals. |
| `amountInclVat` | boolean | no | Whether amount includes VAT. Default: `true`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Billwerkplus API returns.

## Native endpoint

Through the native Billwerkplus API, this operation is `POST /plan` (base URL `https://api.frisbii.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-plan.md) for the provider-specific parameters and requirements.

