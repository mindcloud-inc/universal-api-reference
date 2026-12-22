# TalentLMS: Get User

Retrieves a user from a TalentLMS domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TalentLMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/get-user/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/get-user/run', {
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
| `id` | number | yes | Numeric user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availableTypes": [
        {}
      ],
      "avatar": {},
      "credits": 1,
      "customFields": [
        {}
      ],
      "deactivationDate": "string",
      "description": "string",
      "email": "ava@example.com",
      "emailNotifications": true,
      "id": 1,
      "locale": "string",
      "login": "string",
      "name": "Ava Chen",
      "status": "string",
      "surname": "Ava Chen",
      "timezone": "string",
      "userType": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableTypes` | array<object> |  |
| `avatar` | object |  |
| `credits` | number |  |
| `customFields` | array<object> |  |
| `deactivationDate` | string |  |
| `description` | string |  |
| `email` | string |  |
| `emailNotifications` | boolean |  |
| `id` | number |  |
| `locale` | string |  |
| `login` | string |  |
| `name` | string |  |
| `status` | string |  |
| `surname` | string |  |
| `timezone` | string |  |
| `userType` | object |  |

## Native endpoint

Through the native TalentLMS API, this operation is `GET /users/:id` (base URL `https://{{credentials.domain}}.talentlms.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

