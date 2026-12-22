# Timely: List Users

Retrieves users from Timely.

```
POST https://connect.mindcloud.co/v2/universal/apps/timely/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timely/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timely/actions/list-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | Workspace id |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Maximum number of results to return Default: `100`. |
| `offset` | number | no | Number of results to skip Default: `0`. |
| `order` | string | no | Sort order Default: `desc`. |
| `filter` | string | no | Filter for deleted users |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "active_projects_count": 1,
      "admin": true,
      "avatar": {
        "large": "string",
        "large_retina": "string",
        "medium": "string",
        "medium_retina": "string",
        "small": "string",
        "small_retina": "string"
      },
      "created_at": 1,
      "day_view_onboarded": true,
      "default_hour_rate": 1,
      "deleted": true,
      "email": "ava@example.com",
      "external_id": "string",
      "hide_hourly_rate": true,
      "hide_internal_hourly_rate": true,
      "id": 1,
      "internal_hour_rate": 1,
      "last_received_memories_date": "string",
      "memory_onboarded": true,
      "memory_retention_days": "string",
      "name": "Ava Chen",
      "role": {
        "id": 1,
        "name": "Ava Chen"
      },
      "role_id": 1,
      "sign_in_count": "string",
      "time_zone": "string",
      "type": "string",
      "updated_at": 1,
      "user_level": "string",
      "weekdays": "string",
      "weekly_capacity": 1,
      "work_days": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `active_projects_count` | number |  |
| `admin` | boolean |  |
| `avatar` | object |  |
| `avatar.large` | string |  |
| `avatar.large_retina` | string |  |
| `avatar.medium` | string |  |
| `avatar.medium_retina` | string |  |
| `avatar.small` | string |  |
| `avatar.small_retina` | string |  |
| `created_at` | number |  |
| `day_view_onboarded` | boolean |  |
| `default_hour_rate` | number |  |
| `deleted` | boolean |  |
| `email` | string |  |
| `external_id` | string |  |
| `hide_hourly_rate` | boolean |  |
| `hide_internal_hourly_rate` | boolean |  |
| `id` | number |  |
| `internal_hour_rate` | number |  |
| `last_received_memories_date` | string |  |
| `memory_onboarded` | boolean |  |
| `memory_retention_days` | string |  |
| `name` | string |  |
| `role` | object |  |
| `role_id` | number |  |
| `role.id` | number |  |
| `role.name` | string |  |
| `sign_in_count` | string |  |
| `time_zone` | string |  |
| `type` | string |  |
| `updated_at` | number |  |
| `user_level` | string |  |
| `weekdays` | string |  |
| `weekly_capacity` | number |  |
| `work_days` | string |  |

## Native endpoint

Through the native Timely API, this operation is `GET /1.1/{account_id}/users` (base URL `https://api.timelyapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

