# Leave Dates: List Leave Types

Retrieves leave types for a company in Leave Dates.

```
POST https://connect.mindcloud.co/v2/universal/apps/leaveDates/actions/list-leave-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leave Dates `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leaveDates/actions/list-leave-types/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leaveDates/actions/list-leave-types/run', {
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "accounts_to_conflicts": true,
      "allowance_type_id": "string",
      "approval": true,
      "colour": "string",
      "company_id": "string",
      "description": "string",
      "display_code": "string",
      "display_icon": "string",
      "id": "string",
      "is_holiday": true,
      "name": "Ava Chen",
      "only_admin": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accounts_to_conflicts` | boolean |  |
| `allowance_type_id` | string |  |
| `approval` | boolean |  |
| `colour` | string |  |
| `company_id` | string |  |
| `description` | string |  |
| `display_code` | string |  |
| `display_icon` | string |  |
| `id` | string |  |
| `is_holiday` | boolean |  |
| `name` | string |  |
| `only_admin` | boolean |  |

## Native endpoint

Through the native Leave Dates API, this operation is `GET /leave-types` (base URL `https://api.leavedates.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-leave-types.md) for the provider-specific parameters and requirements.

