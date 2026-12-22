# WorkOS: Update a user

Updates a user in your WorkOS environment.

```
POST https://connect.mindcloud.co/v2/universal/apps/workOS/actions/update-a-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WorkOS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workOS/actions/update-a-user/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workOS/actions/update-a-user/run', {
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
| `id` | string | yes | The unique ID of the user. |
| `email` | string | no | The email address of the user. |
| `first_name` | string | no | The first name of the user. |
| `last_name` | string | no | The last name of the user. |
| `email_verified` | boolean | no | Whether the user's email has been verified. |
| `password` | string | no | The password to set for the user. |
| `password_hash` | string | no | The hashed password to set for the user. Mutually exclusive with `password`. |
| `password_hash_type` | string | no | The algorithm originally used to hash the password, used when providing a `password_hash`. |
| `metadata` | object | no | Object containing metadata key/value pairs associated with the user. |
| `external_id` | string | no | The external ID of the user. |
| `locale` | string | no | The user's preferred locale. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "email_verified": true,
      "external_id": "string",
      "first_name": "Ava",
      "id": "string",
      "last_name": "Chen",
      "last_sign_in_at": "2026-05-07T12:00:00.000Z",
      "locale": "string",
      "message": "string",
      "metadata": {},
      "object": "string",
      "profile_picture_url": "https://example.com",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date | An ISO 8601 timestamp. |
| `email` | string | The email address of the user. |
| `email_verified` | boolean | Whether the user's email has been verified. |
| `external_id` | string | The external ID of the user. |
| `first_name` | string | The first name of the user. |
| `id` | string | The unique ID of the user. |
| `last_name` | string | The last name of the user. |
| `last_sign_in_at` | date | The timestamp when the user last signed in. |
| `locale` | string | The user's preferred locale. |
| `message` | string | WorkOS response field message. |
| `metadata` | object | Object containing metadata key/value pairs associated with the user. |
| `object` | string | Distinguishes the user object. |
| `profile_picture_url` | string | A URL reference to an image representing the user. |
| `updated_at` | date | An ISO 8601 timestamp. |

## Native endpoint

Through the native WorkOS API, this operation is `PUT /user_management/users/{id}` (base URL `https://api.workos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-a-user.md) for the provider-specific parameters and requirements.

