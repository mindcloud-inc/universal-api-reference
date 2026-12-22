# Natif.ai: List User Management Users

Retrieves users from Natif.ai user management.

```
POST https://connect.mindcloud.co/v2/universal/apps/natifai/actions/list-user-management-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Natif.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/natifai/actions/list-user-management-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/natifai/actions/list-user-management-users/run', {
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
      "communication_language": "string",
      "first_name": "Ava",
      "job_title": "string",
      "last_name": "Chen",
      "phone": "string",
      "role": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `communication_language` | string |  |
| `first_name` | string |  |
| `job_title` | string |  |
| `last_name` | string |  |
| `phone` | string |  |
| `role` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Natif.ai API, this operation is `GET /user-management/users` (base URL `https://api.natif.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-management-users.md) for the provider-specific parameters and requirements.

