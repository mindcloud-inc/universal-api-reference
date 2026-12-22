# Leave Dates: List Employments

Retrieves employment records for a company in Leave Dates.

```
POST https://connect.mindcloud.co/v2/universal/apps/leaveDates/actions/list-employments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leave Dates `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leaveDates/actions/list-employments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "company": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leaveDates/actions/list-employments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "company": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `company` | string | yes |  |
| `departmentId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company_id": "string",
      "created_at": "string",
      "deleted_at": "string",
      "department": {},
      "email": "ava@example.com",
      "full_name": "Ava Chen",
      "holiday_location": "string",
      "id": "string",
      "is_admin": true,
      "is_approver": true,
      "status": "string",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company_id` | string |  |
| `created_at` | string |  |
| `deleted_at` | string |  |
| `department` | object |  |
| `email` | string |  |
| `full_name` | string |  |
| `holiday_location` | string |  |
| `id` | string |  |
| `is_admin` | boolean |  |
| `is_approver` | boolean |  |
| `status` | string |  |
| `timezone` | string |  |

## Native endpoint

Through the native Leave Dates API, this operation is `GET /employments` (base URL `https://api.leavedates.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-employments.md) for the provider-specific parameters and requirements.

