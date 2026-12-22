# actiTIME: Get User

Retrieves a specific user from actiTIME.

```
POST https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a actiTIME `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | User ID or username. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "allowedActions": {
        "canSubmitTimetrack": true
      },
      "departmentId": 1,
      "email": "ava@example.com",
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "hired": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "lastName": "Chen",
      "middleName": "Ava Chen",
      "releaseDate": "2026-05-07T12:00:00.000Z",
      "timeZoneGroupId": 1,
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Whether the user account is active. |
| `allowedActions.canSubmitTimetrack` | boolean | Whether the user can submit time track. |
| `departmentId` | number | Department identifier. |
| `email` | string | Email address. |
| `firstName` | string | First name. |
| `fullName` | string | Full display name. |
| `hired` | date | Hire date. |
| `id` | number | Unique user identifier. |
| `lastName` | string | Last name. |
| `middleName` | string | Middle name or initial. |
| `releaseDate` | date | Release date. |
| `timeZoneGroupId` | number | Time zone group identifier. |
| `username` | string | Unique username. |

## Native endpoint

Through the native actiTIME API, this operation is `GET /users/:uid` (base URL `{{credentials.instanceUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

