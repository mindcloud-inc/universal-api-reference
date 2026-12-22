# Seven Time: Get User

Retrieves a user from a Seven Time workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seven Time `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/get-user/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/get-user/run', {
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
| `id` | string | yes | The _id of the user to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cellPhone": "string",
      "createdDate": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "employeeNumber": "string",
      "firstName": "Ava",
      "Id": "string",
      "isActivated": true,
      "isActive": true,
      "language": "string",
      "lastName": "Chen",
      "modifiedDate": "2026-05-07T12:00:00.000Z",
      "personalNumber": "string",
      "userName": "Ava Chen",
      "userRoleId": 1,
      "workPhone": "string",
      "workSchedules": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cellPhone` | string |  |
| `createdDate` | date |  |
| `email` | string |  |
| `employeeNumber` | string |  |
| `firstName` | string |  |
| `Id` | string |  |
| `isActivated` | boolean |  |
| `isActive` | boolean |  |
| `language` | string |  |
| `lastName` | string |  |
| `modifiedDate` | date |  |
| `personalNumber` | string |  |
| `userName` | string |  |
| `userRoleId` | number |  |
| `workPhone` | string |  |
| `workSchedules` | array<object> |  |

## Native endpoint

Through the native Seven Time API, this operation is `GET /users/:_id` (base URL `https://app.seventime.se/api/2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

