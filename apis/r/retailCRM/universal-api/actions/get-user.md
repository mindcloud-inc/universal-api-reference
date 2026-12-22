# retailCRM: Get User

Retrieves a user from retailCRM by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/retailCRM/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a retailCRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/retailCRM/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/retailCRM/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "createdAt": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "groups": [
        {
          "code": "string",
          "id": 1,
          "name": "Ava Chen"
        }
      ],
      "id": 1,
      "isAdmin": true,
      "isManager": true,
      "lastOnline": "string",
      "mgUserId": 1,
      "online": true,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `createdAt` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `groups[].code` | string |  |
| `groups[].id` | number |  |
| `groups[].name` | string |  |
| `id` | number |  |
| `isAdmin` | boolean |  |
| `isManager` | boolean |  |
| `lastOnline` | string |  |
| `mgUserId` | number |  |
| `online` | boolean |  |
| `status` | string |  |

## Native endpoint

Through the native retailCRM API, this operation is `GET /users/:id` (base URL `{{credentials.accountUrl}}/api/v5`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

