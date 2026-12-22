# Cryptlex: Update User

Updates an existing user in Cryptlex.

```
POST https://connect.mindcloud.co/v2/universal/apps/cryptlex/actions/update-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryptlex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryptlex/actions/update-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryptlex/actions/update-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique identifier for the user. |
| `email` | string | no | Email address for the user. |
| `firstName` | string | no | First name for the user. |
| `lastName` | string | no | Last name for the user. |
| `company` | string | no | Company name for the user. |
| `role` | string | no | Role assigned to the user. |
| `allowCustomerPortalAccess` | boolean | no | Whether the user can access the customer portal. |
| `tags` | list<string> | no | Tags to attach to the user. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowCustomerPortalAccess": true,
      "company": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "id": "string",
      "lastLoginAt": "2026-05-07T12:00:00.000Z",
      "lastSeenAt": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "role": "string",
      "twoFactorEnabled": true,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowCustomerPortalAccess` | boolean |  |
| `company` | string |  |
| `createdAt` | date |  |
| `email` | string |  |
| `id` | string |  |
| `lastLoginAt` | date |  |
| `lastSeenAt` | date |  |
| `name` | string |  |
| `role` | string |  |
| `twoFactorEnabled` | boolean |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Cryptlex API, this operation is `PATCH /v3/users/:id` (base URL `https://api.cryptlex.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-user.md) for the provider-specific parameters and requirements.

