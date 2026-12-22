# Callingly: Get Lead

Retrieves a lead from Callingly.

```
POST https://connect.mindcloud.co/v2/universal/apps/callingly/actions/get-lead/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Callingly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callingly/actions/get-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callingly/actions/get-lead/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The Callingly lead ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account_id": 1,
      "category": "string",
      "company": "string",
      "created_at": "string",
      "email": "ava@example.com",
      "fname": "Ava Chen",
      "id": 1,
      "is_blocked": 1,
      "is_stopped": 1,
      "lead_owner_id": 1,
      "lname": "Ava Chen",
      "phone_number": "string",
      "scheduled_call_at": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_id` | number |  |
| `category` | string |  |
| `company` | string |  |
| `created_at` | string |  |
| `email` | string |  |
| `fname` | string |  |
| `id` | number |  |
| `is_blocked` | number |  |
| `is_stopped` | number |  |
| `lead_owner_id` | number |  |
| `lname` | string |  |
| `phone_number` | string |  |
| `scheduled_call_at` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Callingly API, this operation is `GET /v1/leads/{{id}}` (base URL `https://api.callingly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lead.md) for the provider-specific parameters and requirements.

