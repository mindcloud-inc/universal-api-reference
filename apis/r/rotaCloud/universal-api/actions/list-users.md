# RotaCloud: List Users

Lists users in RotaCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RotaCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/list-users/run', {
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
      "created_at": 1,
      "default_role": 1,
      "deleted": true,
      "email": "ava@example.com",
      "first_name": "Ava",
      "id": 1,
      "last_name": "Chen",
      "level": "string",
      "locations": [
        1
      ],
      "metadata": {},
      "phone": "string",
      "roles": [
        1
      ],
      "salary_type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | number |  |
| `default_role` | number |  |
| `deleted` | boolean |  |
| `email` | string |  |
| `first_name` | string |  |
| `id` | number |  |
| `last_name` | string |  |
| `level` | string |  |
| `locations` | array<number> |  |
| `metadata` | object |  |
| `phone` | string |  |
| `roles` | array<number> |  |
| `salary_type` | string |  |

## Native endpoint

Through the native RotaCloud API, this operation is `GET /v1/users` (base URL `https://api.rotacloud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

