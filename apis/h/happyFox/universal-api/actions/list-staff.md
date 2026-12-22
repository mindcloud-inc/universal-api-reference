# HappyFox: List Staff

Retrieves staff members from HappyFox.

```
POST https://connect.mindcloud.co/v2/universal/apps/happyFox/actions/list-staff/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HappyFox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happyFox/actions/list-staff/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/happyFox/actions/list-staff/run', {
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
      "active": true,
      "categories": [
        1
      ],
      "email": "ava@example.com",
      "id": 1,
      "isAccountAdmin": true,
      "name": "Ava Chen",
      "permissions": [
        "string"
      ],
      "role": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Whether the staff member is active. |
| `categories` | array<number> | Category IDs assigned to the staff member. |
| `email` | string | Staff member email address. |
| `id` | number | HappyFox staff member ID. |
| `isAccountAdmin` | boolean | Whether the staff member is an account administrator. |
| `name` | string | Staff member display name. |
| `permissions` | array<string> | Granted permission slugs for the staff member. |
| `role` | object | Role assigned to the staff member. |

## Native endpoint

Through the native HappyFox API, this operation is `GET /staff/` (base URL `https://{{credentials.accountDomain}}/api/1.1/json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-staff.md) for the provider-specific parameters and requirements.

