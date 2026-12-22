# Leave Dates: List Companies

Retrieves companies available to the authenticated user in Leave Dates.

```
POST https://connect.mindcloud.co/v2/universal/apps/leaveDates/actions/list-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leave Dates `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leaveDates/actions/list-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leaveDates/actions/list-companies/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "allowance_unit_is_days": true,
      "billing_status": "string",
      "current_billing_plan": "string",
      "employments_count": 1,
      "id": "string",
      "minutes_per_working_day": 1,
      "name": "Ava Chen",
      "owner_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowance_unit_is_days` | boolean |  |
| `billing_status` | string |  |
| `current_billing_plan` | string |  |
| `employments_count` | number |  |
| `id` | string |  |
| `minutes_per_working_day` | number |  |
| `name` | string |  |
| `owner_id` | string |  |

## Native endpoint

Through the native Leave Dates API, this operation is `GET /companies` (base URL `https://api.leavedates.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-companies.md) for the provider-specific parameters and requirements.

