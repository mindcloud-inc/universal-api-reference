# Timetoreply: List Users



```
POST https://connect.mindcloud.co/v2/universal/apps/timetoreply/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timetoreply `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timetoreply/actions/list-users/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timetoreply/actions/list-users/run', {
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
| `search` | string | no | Filter users by a search term. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "agent_count": 1,
      "company": "string",
      "company_id": 1,
      "complete_name": "Ava Chen",
      "confirmed": true,
      "country_code": "string",
      "created_at": "string",
      "email": "ava@example.com",
      "firstname": "Ava",
      "hubspot_id": "string",
      "id": 1,
      "is_primary_user": true,
      "last_login_at": "string",
      "last_login_ip": "string",
      "lastname": "Chen",
      "phone": "string",
      "phone_confirmation_code": "string",
      "phone_confirmed": true,
      "php_time_zone": "string",
      "provider": "string",
      "provider_id": "string",
      "role": "string",
      "search_string": "string",
      "timezone": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `agent_count` | number |  |
| `company` | string |  |
| `company_id` | number |  |
| `complete_name` | string |  |
| `confirmed` | boolean |  |
| `country_code` | string |  |
| `created_at` | string |  |
| `email` | string |  |
| `firstname` | string |  |
| `hubspot_id` | string |  |
| `id` | number |  |
| `is_primary_user` | boolean |  |
| `last_login_at` | string |  |
| `last_login_ip` | string |  |
| `lastname` | string |  |
| `phone` | string |  |
| `phone_confirmation_code` | string |  |
| `phone_confirmed` | boolean |  |
| `php_time_zone` | string |  |
| `provider` | string |  |
| `provider_id` | string |  |
| `role` | string |  |
| `search_string` | string |  |
| `timezone` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Timetoreply API, this operation is `GET /api/entities/users` (base URL `https://portal.timetoreply.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

