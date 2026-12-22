# TeamBook: Get User

Retrieves detailed user information from TeamBook.

```
POST https://connect.mindcloud.co/v2/universal/apps/teamBook/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TeamBook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamBook/actions/get-user/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teamBook/actions/get-user/run', {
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
| `userId` | string | yes | The TeamBook user identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "department": {
        "id": "string",
        "name": "Ava Chen"
      },
      "email": "ava@example.com",
      "end_date": "2026-05-07T12:00:00.000Z",
      "first_name": "Ava",
      "id": "string",
      "last_name": "Chen",
      "phone_number": "string",
      "role": "string",
      "start_date": "2026-05-07T12:00:00.000Z",
      "tags": [
        {
          "color": "string",
          "id": 1,
          "name": "Ava Chen"
        }
      ],
      "teams": [
        {
          "id": 1,
          "name": "Ava Chen"
        }
      ],
      "time_zone": "string",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | string |  |
| `created_at` | date |  |
| `department.id` | string |  |
| `department.name` | string |  |
| `email` | string |  |
| `end_date` | date |  |
| `first_name` | string |  |
| `id` | string |  |
| `last_name` | string |  |
| `phone_number` | string |  |
| `role` | string |  |
| `start_date` | date |  |
| `tags[].color` | string |  |
| `tags[].id` | number |  |
| `tags[].name` | string |  |
| `teams[].id` | number |  |
| `teams[].name` | string |  |
| `time_zone` | string |  |
| `updated_at` | date |  |

## Native endpoint

Through the native TeamBook API, this operation is `GET /users/{userId}` (base URL `https://web.teambookapp.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

