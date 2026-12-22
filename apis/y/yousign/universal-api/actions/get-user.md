# Yousign: Get User

Retrieves a user from Yousign.

```
POST https://connect.mindcloud.co/v2/universal/apps/yousign/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yousign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yousign/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yousign/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | The Yousign user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatar": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": "string",
      "isActive": true,
      "jobTitle": "string",
      "lastName": "Chen",
      "locale": "string",
      "phoneNumber": "string",
      "role": "string",
      "source": "string",
      "status": "string",
      "workspaces": [
        {
          "id": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | string | User avatar URL. |
| `createdAt` | date | User creation timestamp. |
| `email` | string | User email address. |
| `firstName` | string | User first name. |
| `id` | string | User ID. |
| `isActive` | boolean | Whether the user is active. |
| `jobTitle` | string | User job title. |
| `lastName` | string | User last name. |
| `locale` | string | User locale. |
| `phoneNumber` | string | User phone number in E.164 format. |
| `role` | string | User role. |
| `source` | string | Source that created the user. |
| `status` | string | User lifecycle status. |
| `workspaces[].id` | string | Workspace ID visible to the user. |

## Native endpoint

Through the native Yousign API, this operation is `GET /users/:userId` (base URL `https://api-sandbox.yousign.app/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

