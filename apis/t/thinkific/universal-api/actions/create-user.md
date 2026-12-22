# Thinkific: Create User

Creates a new user in Thinkific.

```
POST https://connect.mindcloud.co/v2/universal/apps/thinkific/actions/create-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Thinkific `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thinkific/actions/create-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com",
    "firstName": "Ava",
    "lastName": "Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thinkific/actions/create-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | User email address. |
| `firstName` | string | yes | User first name. |
| `lastName` | string | yes | User last name. |
| `sendWelcomeEmail` | boolean | no | Send a welcome email when creating the user. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "administeredCourseIds": [
        1
      ],
      "createdAt": "string",
      "customProfileFields": [
        {}
      ],
      "email": "ava@example.com",
      "externalSource": "string",
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "id": 1,
      "lastName": "Chen",
      "roles": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `administeredCourseIds` | array<number> |  |
| `createdAt` | string |  |
| `customProfileFields` | array<object> |  |
| `email` | string |  |
| `externalSource` | string |  |
| `firstName` | string |  |
| `fullName` | string |  |
| `id` | number |  |
| `lastName` | string |  |
| `roles` | array<string> |  |

## Native endpoint

Through the native Thinkific API, this operation is `POST /users` (base URL `https://api.thinkific.com/api/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-user.md) for the provider-specific parameters and requirements.

